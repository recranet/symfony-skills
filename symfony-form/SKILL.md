---
name: symfony-form
description: "Symfony forms (symfony/form) for HTML form handling - #[AsFormType] and #[FormField] forms on data classes, PolymorphicCollectionType, multi-step form flows (AbstractFlowType, nested and grouped steps, navigator buttons, step data storage), CurrencyType filtering by date and legal tender. Use whenever a Symfony project builds, renders or processes an HTML form or a wizard, even if the user proposes reading $request->request by hand or a hand-written session wizard."
---

# symfony/form

## Multi-step forms

A flow type extends `AbstractFlowType` and implements `buildFormFlow()`
(`AbstractFlowType`, `FormFlowBuilderInterface` and `FormFlowInterface` are in
`Symfony\Component\Form\Flow`, the button types such as `NavigatorFlowType` in
`Symfony\Component\Form\Flow\Type`):

```php
public function buildFormFlow(FormFlowBuilderInterface $builder, array $options): void
{
    $builder->addStep('personal', PersonalType::class);
    $builder->addStep('job', JobType::class, skip: fn (SignUp $data) => !$data->worker);
    $builder->add('navigator', NavigatorFlowType::class);
}
```

- `configureOptions()` must set `step_property_path` (the data property holding
  the current step name, e.g. `'currentStep'`) next to `data_class`.
- Controller: `createForm()` returns a `FormFlowInterface` for a flow type
  (declared `FormInterface`: add `/** @var FormFlowInterface $flow */` for
  static analysis); `handleRequest()` as usual. The flow is done
  when `isSubmitted() && isValid() && isFinished()`, and `getData()` then holds
  every step's data.
- Only the current step's form is added, as a child named after the step:
  give step types `inherit_data: true`, or a `data_class` stored in that
  property (no unscoped `#[Assert\Valid]` on it: it cascades into unreached
  steps).
- Validation groups: `['Default', '<current step>']`. Validated elsewhere as a
  whole: `#[Assert\Valid(groups: ['<step>'], restrictGroups: false)]`.
- Nesting: `addStep($builder->createStep('flight', FlightType::class)->addStep('outbound', OutboundType::class))`,
  or `createStepGroup('flight')` for a parent without fields. A skipped step
  skips its branch; all steps still map onto the flow's data.
- `getStepForm()` runs the clicked button's action and returns the next
  step's form: always render its result (`'form' => $flow->getStepForm()`).
- `NavigatorFlowType` adds `previous`/`next`/`finish`, shown only where they
  apply. `PreviousFlowType` and `ResetFlowType` set `clear_submission: true`
  (step input dropped, not validated). Custom buttons: `NextFlowType` etc. with
  `include_if` (step names or `fn (FormFlowCursor $cursor): bool`, `Symfony\Component\Form\Flow`), or `ButtonFlowType`
  with `handler: fn (mixed $data, ButtonFlowInterface $button, FormFlowInterface $flow) => ...`
  (the two interfaces in `Symfony\Component\Form\Flow`),
  which moves the flow itself (`$flow->moveNext()`, `movePrevious(?string $step)`,
  `reset()`); its return value is ignored.
  `with_reset: true` on the navigator adds `reset`.
- Data lives in the session (`data_storage` to change) and replaces the data
  passed to `createForm()` until reset; the key is the type class and form
  name, so give each record its own name (`createNamed`) or `data_storage`
  (a `Flow\DataStorage\DataStorageInterface`, e.g.
  `new SessionDataStorage('import-'.$id, $requestStack)`). It
  is a copy (entities come back detached: use a DTO). On finish, `auto_reset`
  clears it; `getData()` still has the data.
- Turbo needs a redirect after a successful submission: once `getStepForm()`
  has moved a valid step on, answer 303 to the same URL (the session keeps the
  flow at the new step) unless `isFinished()`, and render on the GET with 200.
  `render()` answers 422 on its own for a submitted, invalid form.
- Twig: `form.vars.visible_steps` (`name`, `position`, `is_current_step`, ...);
  `form_flow_*(form)`: `current_step`, `step_index`, `total_steps`, `steps`,
  `is_last_step`, `can_move_next`, ...; the counts include skipped and group
  steps, so build progress from `visible_steps`.
- `visible_steps` holds root steps only; recurse through `visible_children`. A
  group is never current: highlight it with `has_current_step_descendant`
  (also `level`, `is_group`, `is_before_current_step`).

## Forms on data classes

- `#[AsFormType(['label' => 'User'])]` on a data class and `#[FormField]` on
  its public properties (in `Symfony\Component\Form\Attribute`) make it a form
  type with that class as `data_class`. A bare `#[FormField]` guesses the type;
  `#[FormField(TextareaType::class, ['label' => 'Bio'], name: 'about')]` sets
  type, options and field name.
- The class is the form type (`createForm()`, `->add()`, `entry_type`). It
  must be in a directory the service config loads (older recipes exclude
  `src/Entity/`).
- Options are compiled: no closures or runtime values; a callable is
  `[new Reference(Svc::class), 'method']`. Listeners, transformers and runtime
  fields go in an `AbstractTypeExtension` whose `getExtendedTypes()` returns the
  data class.

## Types

- `CurrencyType` lists only legal tender active today, so stored legacy codes
  fail; `active_at: null, legal_tender: null` lists all (also
  `not_active_at`, `include_undated`).
- `UrlType` `default_protocol` defaults to `null` (input kept as typed);
  `'http'` prepends `http://` to input without a scheme.
- A required, collapsed `ChoiceType` renders its placeholder `hidden`;
  `placeholder_attr: []` (or `required: false`) restores it.
- `EntityType` `uid_format`: symfony-uid.
- `PolymorphicCollectionType`: `entry_types` keyed by name and an
  `EntryTypeProviderInterface` `entry_type_provider` (`forModelData(mixed $data)`
  and `forSubmittedData(mixed $data)` return the `int|string` key; add an unmapped hidden key field to
  each entry type); per-key `entry_options`, `data-prototype-<key>`.
- `entry_name: 'id'` (or a callable `fn (mixed $entry, int|string $key)`
  returning the name) on both collection types names entry
  forms by id, so reordering between render and submit can't misroute data;
  prefix new ones (`new_1`).
- A `data_class` with required constructor arguments or promoted readonly
  properties is built from same-named fields. Editing a promoted readonly
  field creates a new object (only if every property is promoted, else the
  form fails), so `getData()` is not the object passed in.
- For fields added without a type, when validator and Doctrine metadata don't
  decide, type and `required` (false if nullable or `bool`) come from PHP
  property types; text/number fields on non-nullable properties get
  `empty_data` `''`/`'0'`, so an empty `int` becomes `0` and passes `NotBlank`.
- `FormEvents::POST_VALIDATE` fires on every form after the root is
  validated. `hash_property_path` hashes in it, only when the whole form is
  valid. Both need symfony/validator (ValidationBundle, not disabled);
  symfony/form alone doesn't enable it.
- `allow_array_submission: true` lets `PRE_SUBMIT` listeners turn an array into a scalar.
- `ChoiceType` `sort_choices` (by translated label, needs intl),
  `choice_help`; `BoundsType` for ranges: children `from` and
  `to` of `type` (default `TextType`), `options`/`from_options`/`to_options`,
  `compare: true` (or a callable) rejects from > to. The data is an array with
  `from` and `to` keys, or an object with those properties.
- Date/time types take `input: 'date_point'`; enum properties guess `EnumType`.
- Nested options: `$resolver->setOptions('address', function (OptionsResolver $r) {...})`;
  `setDefault()` takes that closure as the default value itself.
- `sanitize_html` on text fields: symfony-html-sanitizer.

Namespaces: `PolymorphicCollectionType`, `BoundsType` (`Symfony\Component\Form\Extension\Core\Type`), `EntryTypeProviderInterface` (`Symfony\Component\Form`).

https://symfony.com/doc/8.2/forms.html
