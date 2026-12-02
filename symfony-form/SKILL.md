---
name: symfony-form
description: "Symfony forms (symfony/form) for HTML form handling - #[AsFormType] and #[FormField] forms on data classes, PolymorphicCollectionType, multi-step form flows (AbstractFlowType, nested and grouped steps, navigator buttons, step data storage), CurrencyType filtering by date and legal tender. Use whenever a Symfony project builds, renders or processes an HTML form or a wizard, even if the user proposes reading $request->request by hand or a hand-written session wizard."
---

# symfony/form

## Multi-step forms

```php
final class SignUpType extends AbstractFlowType // Symfony\Component\Form\Flow\
{
    public function buildFormFlow(FormFlowBuilderInterface $builder, array $options): void
    {
        $builder->addStep('personal', PersonalType::class);
        $builder->addStep('job', JobType::class, skip: fn (SignUp $data) => !$data->worker);
        $builder->add('navigator', NavigatorFlowType::class);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults([
            'data_class' => SignUp::class,
            'step_property_path' => 'currentStep', // required
        ]);
    }
}

// controller
$flow = $this->createForm(SignUpType::class, new SignUp());
$flow->handleRequest($request);
if ($flow->isSubmitted() && $flow->isValid() && $flow->isFinished()) {
    // $flow->getData() holds every step's data
}
return $this->render('signup.html.twig', ['form' => $flow->getStepForm()]);
```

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
  step's form: always render its result.
- `NavigatorFlowType` adds `previous`/`next`/`finish`, shown only where they
  apply. `PreviousFlowType` and `ResetFlowType` set `clear_submission: true`
  (step input dropped, not validated). Custom buttons: `NextFlowType` etc. with
  `include_if` (step names or a `FormFlowCursor` callable), or `ButtonFlowType`
  with `handler: fn ($data, $button, FormFlowInterface $flow) => ...`.
  `with_reset: true` on the navigator adds `reset`.
- Data lives in the session (`data_storage` to change) and replaces the data
  passed to `createForm()` until reset; the key is the type class and form
  name, so give each record its own name (`createNamed`) or `data_storage`. It
  is a copy (entities come back detached: use a DTO). On finish, `auto_reset`
  clears it; `getData()` still has the data.
- Turbo: render with status 200 first, 422 when invalid, 303 after a valid step.
- Twig: `form.vars.visible_steps` (`name`, `position`, `is_current_step`, ...);
  `form_flow_*(form)`: `current_step`, `step_index`, `total_steps`, `steps`,
  `is_last_step`, `can_move_next`, ...; the counts include skipped and group
  steps, so build progress from `visible_steps`.
- `visible_steps` holds root steps only; recurse through `visible_children`. A
  group is never current: highlight it with `has_current_step_descendant`
  (also `level`, `is_group`, `is_before_current_step`).

## Forms on data classes

```php
#[AsFormType(['label' => 'User'])] // Symfony\Component\Form\Attribute\
class UserDto
{
    #[FormField] // type guessed
    public ?string $name = null;

    #[FormField(TextareaType::class, ['label' => 'Bio'], name: 'about')]
    public ?string $bio = null;
}
```

- The class is the form type (`createForm()`, `->add()`, `entry_type`). It
  must be in a directory the service config loads (older recipes exclude
  `src/Entity/`).
- Options are compiled: no closures or runtime values; a callable is
  `[new Reference(Svc::class), 'method']`. Listeners, transformers and runtime
  fields go in a type extension extending the data class.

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
  `EntryTypeProviderInterface` `entry_type_provider` (`forModelData()`,
  `forSubmittedData()` return the key; add an unmapped hidden key field to
  each entry type); per-key `entry_options`, `data-prototype-<key>`.
- `entry_name: 'id'` (or a callable) on both collection types names entry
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
  `choice_help`; `BoundsType` for from/to ranges.
- Date/time types take `input: 'date_point'`; enum properties guess `EnumType`.
- Nested options: `$resolver->setOptions('address', function (OptionsResolver $r) {...})`;
  `setDefault()` takes that closure as the default value itself.
- `sanitize_html` on text fields: symfony-html-sanitizer.

https://symfony.com/doc/8.2/forms.html
