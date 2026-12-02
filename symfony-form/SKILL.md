---
name: symfony-form
description: "Symfony forms (symfony/form) for HTML form handling - multi-step form flows (AbstractFlowType, steps, navigator buttons, step data storage), CurrencyType filtering by date and legal tender. Use whenever a Symfony project builds, renders or processes an HTML form or a wizard, even if the user proposes reading $request->request by hand or a hand-written session wizard."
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
- Validation groups: `['Default', '<current step>']`.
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
