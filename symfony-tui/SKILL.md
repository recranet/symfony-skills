---
name: symfony-tui
description: Interactive terminal UIs with symfony/tui - Tui, widgets, CSS-like stylesheets and Tailwind classes, focus, keybindings, the Revolt tick loop, VirtualTerminal tests. Use when a console command needs a full-screen or interactive terminal interface (instead of Console helpers, Laravel Prompts, php-tui or hand-written ANSI) or when editing code that uses Symfony\Component\Tui.
---

# symfony/tui

`symfony/tui`: PHP >= 8.4.1, `revolt/event-loop`, experimental API. No
bundle/DI: build the `Tui` in the command's `__invoke()`. Classes, all under
`Symfony\Component\Tui`: `Tui`, `Widget\*Widget`, `Style\{Style,StyleSheet,TailwindStylesheet}`,
`Input\Keybindings`, `Event\InputEvent`, `Terminal\{VirtualTerminal,ScreenBuffer}`.

```php
$tui = new Tui(new StyleSheet([':root' => new Style(gap: 1)]));
$input = (new InputWidget())->setPrompt('Name: ');
$input->onSubmit(static fn () => $tui->stop());
$tui->add($input);
$tui->run(); // blocks until stop(), then restores the terminal
// then $input->wasSubmitted(), $input->getValue()
```

- No default quit key: raw mode makes Ctrl+C input, not SIGINT. It reaches
  the focused widget (Input/SelectList/SettingsList treat it as cancel →
  `onCancel()`) unless `$tui->addListener(static function (InputEvent $event) ...)`
  calls `stop()`: match with
  `(new Keybindings(['quit' => ['ctrl+c']]))->matches($event->getData(), 'quit')`.
- The root `ContainerWidget` is styled with `:root`. Rendering is inline (no
  alternate screen); content taller than the terminal shows its bottom part.
- `addListener()` infers the event class from the closure's type hint;
  `getTarget()` is the widget. `InputEvent` comes before focus handling;
  `stopPropagation()` consumes the key. Per widget: `onSubmit()`,
  `onCancel()`, `onChange()`, `onSelect()` or `on(Event::class, ...)`;
  removing a widget from the tree drops these.

## Widgets

- `EditorWidget`: Enter submits, Shift+Enter (Ctrl+J without Kitty) adds a
  line, Ctrl+C is ignored.
- `SelectListWidget($items, maxVisible: 5)` with `['value' =>, 'label' =>,
  'description' =>]` items (`setFilter()` matches the start of `value`).
  `SettingsListWidget([new SettingItem(id:, label:, currentValue:, values:)])`.
- `MarkdownWidget` needs `league/commonmark` and `tempest/highlight`.
  `LoaderWidget`/`CancellableLoaderWidget` start stopped: call `start()`.
- `ContainerWidget` stacks vertically; `Style(direction: Direction::Horizontal,
  gap:, flex:)`, `flex: 0` = intrinsic width, `1+` = share of the rest.
- Custom widget: extend `AbstractWidget` and implement `render(RenderContext
  $context): array`, one string per row, none wider than
  `$context->getColumns()` (else `RenderException`).
  Renders are cached: call `$this->invalidate()` on every state change.
  Input widgets add `FocusableInterface`, `FocusableTrait`,
  `KeybindingsTrait`, implement `handleInput(string $data): void` and
  override `protected static function getDefaultKeybindings(): array`; match
  with `$this->getKeybindings()->matches($data, 'action')`. To hold
  children, extend or wrap `ContainerWidget`: child wiring is internal.

## Styling

- `Style` is immutable; `null` properties inherit. `padding: Padding::xy(2, 1)`
  and `border: Border::all(1, 'rounded', 'cyan')` are objects, `color:` and
  `background:` take a name, `#hex` or 0-255.
- `StyleSheet` selectors: `*`, FQCN (matches subclasses), `.class`
  (`$widget->addStyleClass()`), states `:root`/`:focus`, sub-elements
  `SelectListWidget::class.'::selected:focus'`. Cascade: `*` < FQCN < class
  < state < `$styleSheet->addBreakpoint(int $minColumns, string $selector, Style $style)` rules < utility classes <
  `setStyle()`.
- Use `TailwindStylesheet` instead of `StyleSheet` for utility classes:
  `addStyleClass('p-2')`, `border border-rounded`, `bg-[#1e1e2e]`, `flex-1`,
  `font-big` (FIGlet). Unknown names stay CSS classes.

## Focus and keys

- Focusable widgets join the F6 / Shift+F6 cycle when added to the tree, in
  the order added, and the first one added gets the focus; `setFocus()` picks
  another.
- Key ids: `Key::ENTER`, `'ctrl+c'`, `'shift+enter'`, `'page_up'`,
  `Key::ctrl('w')`, never raw escape sequences. Ids are not validated: a
  typo never matches and an unknown modifier (`cmd+s`) matches the bare key.
- Keybindings merge per action: widget defaults < `new Tui(keybindings:)` <
  `new XWidget(keybindings:)`/`setKeybindings()`. An overridden action
  replaces all its default keys.

## Tick loop and async

- `$tui->onTick(fn (TickEvent $e) => ...)`: return `true` (or
  `$e->setBusy()`) to tick every 10 ms, `false` = no polling until the next
  input/render, nothing for a 250 ms poll. `getDeltaTime()` for animation.
- Blocking calls (`sleep()`, Process `run()`/`wait()`, PDO) freeze the
  single-threaded UI: use `Amp\async()`, `amphp/process`, `AmpHttpClient` or
  `Amp\delay()` and poll the future in `onTick()`.

## Tests

- `new Tui(terminal: $terminal = new VirtualTerminal(80, 24))`, `add()`, then
  `start()` (not `run()`, which blocks). `$terminal->simulateInput('hello')`
  sends one `InputEvent` per key; `$tui->processRender()` draws.
- Read the screen through a `ScreenBuffer(80, 24)`: `write($terminal->getOutput())`,
  then assert on the string from `getScreen()`; `processRender()` must run
  between `simulateInput()` and that read.

Unit-test a widget with `$widget->render(new RenderContext(40, 24))`.

Namespaces: `Key` (`Input`), `TickEvent` (`Event`), `Direction`, `Padding`, `Border` (`Style`), `RenderContext` (`Render`), `AbstractWidget`, `FocusableInterface`, `FocusableTrait`, `KeybindingsTrait`, `SettingItem` (`Widget`), all under `Symfony\Component\Tui`.

https://symfony.com/doc/8.1/tui/index.html
