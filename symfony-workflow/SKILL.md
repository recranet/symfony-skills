---
name: symfony-workflow
description: "State machines and workflows with symfony/workflow - places, transitions, guards, workflow listeners, marking stores, #[AsWorkflow] classes, backed-enum places, weighted transitions. Use whenever a Symfony model has a status or state field with rules about allowed transitions, even if the user proposes if/else status checks or a third-party state-machine package."
---

# symfony/workflow

- Each workflow under `framework.workflows.<name>` needs `supports: [App\Entity\Order]`
  and `marking_store: { type: method, property: status }`; `method` reads a
  public `getStatus()`/`setStatus()` when present, else the public property.
- `type` defaults to `state_machine` (one current place). A `workflow` marks
  several places at once; its marking property holds `['place' => tokenCount]`.
- Without `supports` or `support_strategy` the workflow is not in the
  registry: it works only injected, not in the Twig `workflow_*` functions.
- `framework.workflows` is an alias of the `workflow` root key (WorkflowBundle,
  shipped by symfony/workflow), which holds the workflows directly:
  `workflow: {order: {...}}`.
- `places` may be left out (taken from the transitions), or be
  `'App\Enum\OrderStatus::*'` (a `FQCN::glob` over constants or enum cases;
  backed-enum cases give their backing values, like `!php/enum` below).
- Autowire with `#[Target('order')] WorkflowInterface $workflow`; matching by
  the parameter name alone (`$orderStateMachine`) is deprecated.
- Events don't carry the workflow: inject it, or use
  `#[AutowireLocator('workflow', 'name')] ServiceLocator` and
  `->get($event->getWorkflowName())`.
- `workflow:dump order --dump-format=mermaid|puml` (dot by default;
  `--with-metadata`; `--with-listeners`, dot only).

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
  `['!workflow.announce']` dispatches all but those (all entries `!` or none).
  Guard events always fire.

## Workflow classes

```php
#[AsWorkflow(supports: Order::class, markingProperty: 'status', places: OrderStatus::class)]
final class OrderStateMachine
{
    use WorkflowTrait;

    #[Transition(from: OrderStatus::Placed, to: OrderStatus::Paid)]
    public const PAY = 'pay';

    #[Transition(from: OrderStatus::Cart, to: OrderStatus::Cancelled)]
    #[Transition(from: OrderStatus::Placed, to: OrderStatus::Cancelled)]
    public const CANCEL = 'cancel';

    #[AsGuardListener(transition: self::PAY)]
    public function guardPay(GuardEvent $event): void
    {
    }
}
```

- Attributes live in `Symfony\Component\Workflow\Attribute`. The name is the
  snake_cased short class name without a `Workflow` or `StateMachine` suffix
  (`order`), unless `name:` is set. Other arguments are the config keys in
  camelCase (`type: WorkflowType::Workflow`, `initialMarking`, `markingStore`,
  `auditTrail`, `eventsToDispatch`, ...).
- A state-machine `#[Transition]` has exactly one `from` and one `to`; repeat
  the attribute for more. In a workflow both take arrays, with
  `new Arc('leg_created', 4)` for a weight (a string; use `->value` for an
  enum case). `#[Transition]` also takes `guard:`, `description:`, `metadata:`.
- `places: OrderStatus::class` (a string-backed enum) makes every case a place
  and rejects any other.
- `#[Place('Waits for payment', metadata: [...], initial: true)]` goes on a
  constant or enum case. The initial marking is `initialMarking`, else the
  `initial: true` places, else the first case of `places`, else the first
  `from` of the first transition.
- `WorkflowTrait` gives the class `can()`, `apply()`, `getMarking()` and the
  other workflow methods: inject the class itself and add domain methods to it.
- Workflow listener attributes in the class listen to its workflow when
  `workflow:` is omitted.

https://symfony.com/doc/8.2/workflow.html
