---
name: symfony-workflow
description: State machines and workflows with symfony/workflow - places, transitions, guards, workflow listeners, marking stores, backed-enum places, weighted transitions. Use whenever a Symfony model has a status or state field with rules about allowed transitions, even if the user proposes if/else status checks or a third-party state-machine package.
---

# symfony/workflow

- Each workflow under `framework.workflows.<name>` needs `supports: [App\Entity\Order]`
  and `marking_store: { type: method, property: status }`; `method` reads a
  public `getStatus()`/`setStatus()` when present, else the public property.
- `type` defaults to `state_machine` (one current place). A `workflow` marks
  several places at once; its marking property holds `['place' => tokenCount]`.
- `places` may be left out (taken from the transitions), or be
  `'App\Enum\OrderStatus::*'` (a `FQCN::glob` over constants or enum cases;
  backed-enum cases give their backing values, like `!php/enum` below).
- Autowire with `#[Target('order')] WorkflowInterface $workflow`; the
  parameter name `$orderStateMachine` (`$orderWorkflow` for a `workflow`) also
  matches.
- `$event->getWorkflow()` is deprecated: inject the workflow, or use
  `#[AutowireLocator('workflow', 'name')] ServiceLocator` and
  `->get($event->getWorkflowName())`.
- `workflow:dump order --dump-format=mermaid|puml` (dot by default;
  `--with-metadata`).

## Backed-enum places

- `places: !php/enum App\Enum\OrderStatus` takes every case;
  `initial_marking`, `from` and `to` take a case
  (`!php/enum App\Enum\OrderStatus::Paid`) or a list of cases.
- Places are the backing values; transition names stay strings.
- In a state machine the marking property may be typed with the enum (a public
  `OrderStatus $status`, or a setter whose first parameter is `OrderStatus`):
  the marking store converts with `OrderStatus::from()`.

## Weighted transitions

Only in a `workflow`; a state machine rejects weights other than 1.

```yaml
start: {from: init, to: [{place: prepare_leg, weight: 4}, prepare_top]}
join: {from: [{place: leg_created, weight: 4}, top_created], to: finished}
```

`join` is enabled once `leg_created` holds 4 tokens;
`$marking->getTokenCount('leg_created')` reads the count.

## Guards and listeners

- `#[AsGuardListener(workflow: 'order', transition: 'ship')]`
  (`Symfony\Component\Workflow\Attribute`) on a method
  taking `GuardEvent`, block with `$event->setBlocked(true, 'reason')`;
  likewise `AsTransitionListener`, `AsCompletedListener`, `AsAnnounceListener`
  (`transition:`) and `AsLeaveListener`, `AsEnterListener`, `AsEnteredListener`
  (`place:`).
- Guards run on every `can()`, `getEnabledTransitions()`, Twig `workflow_can()`
  and `announce`, so they must not change state.
- `events_to_dispatch: ['workflow.completed']` limits the events (`[]`: none);
  guard events always fire.

https://symfony.com/doc/7.4/workflow.html
