---
name: symfony-form
description: "Symfony forms (symfony/form) for HTML form handling - multi-step form flows (AbstractFlowType, steps, navigator buttons, step data storage), CurrencyType filtering by date and legal tender. Use whenever a Symfony project builds, renders or processes an HTML form or a wizard, even if the user proposes reading $request->request by hand or a hand-written session wizard."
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
- Validation groups: `['Default', '<current step>']`.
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
  `is_last_step`, `can_move_next`, ...; the counts include skipped steps, so
  build progress from `visible_steps`.

## Types

- `CurrencyType` lists only legal tender active today, so stored legacy codes
  fail; `active_at: null, legal_tender: null` lists all (also
  `not_active_at`, `include_undated`).
- `UrlType` `default_protocol` defaults to `null` (input kept as typed);
  `'http'` prepends `http://` to input without a scheme.
- A required, collapsed `ChoiceType` renders its placeholder `hidden`;
  `placeholder_attr: []` (or `required: false`) restores it.
- `EntityType` `uid_format`: symfony-uid.
- Date/time types take `input: 'date_point'`; enum properties guess `EnumType`.
- Nested options: `$resolver->setOptions('address', function (OptionsResolver $r) {...})`;
  `setDefault()` takes that closure as the default value itself.
- `sanitize_html` on text fields: symfony-html-sanitizer.

https://symfony.com/doc/8.1/forms.html
