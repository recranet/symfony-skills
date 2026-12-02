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
  they survive removing the widget (only global listeners miss its events
  while detached); `off(Event::class, $listener)` (or all, without
  `$listener`) removes them, so keep the closure in a variable.

## Widgets

- `EditorWidget`: Enter submits, Shift+Enter (Ctrl+J without Kitty) adds a
  line, Ctrl+C is ignored.
- `SelectListWidget($items, maxVisible: 5, multiselect: false, keybindings:)`
  with `['value' =>, 'label' =>, 'description' =>, 'checked' =>]` items
  (`setFilter()` matches the start of `value`). In multiselect Space toggles
  and Enter dispatches `MultiSelectEvent` (`onMultiSelect()`), even with
  nothing checked; `getSelectedItems()`.
  `SettingsListWidget([new SettingItem(id:, label:, currentValue:, values:)])`.
- `MarkdownWidget` needs `league/commonmark` and `tempest/highlight`.
  `LoaderWidget`/`CancellableLoaderWidget` start stopped: call `start()`.
- `TabsWidget` (`add($widget->setLabel('Logs'))` or `[new TabItem($id,
  $label, $widget)]`, `TabPosition`, `onTabChange()`) and
  `CollapsibleWidget(string $summary, AbstractWidget $content, $expanded = false, ?string $description = null)`
  attach only the visible content, so hidden widgets get no focus or input.
  `KeyBindingWidget` shows the focused widget's first key per action
  (`setKeybindingLabels([...])` on a widget picks and orders them;
  `setGlobalKeybindings()` only displays app-wide keys).
- `ContainerWidget` stacks vertically; `Style(direction: Direction::Horizontal,
  gap:, flex:)`, `flex: 0` = intrinsic width, `1+` = share of the rest.
- Custom widget: extend `AbstractWidget` and implement `render(RenderContext
  $context): array`, one string per row, none wider than
  `$context->getColumns()` (else `RenderException`).
  Renders are cached: call `$this->invalidate()` on every state change.
  Input widgets add `FocusableInterface`, `FocusableTrait`,
  `KeybindingsTrait`, implement `handleInput(string $data): void` and
  override `protected static function getDefaultKeybindings(): array`; match
  with `$this->getKeybindings()->matches($data, 'action')`. Hold children
  with `$this->attachChild($child)`/`detachChild()` (also in the
  constructor) and render them with `$this->getContext()->renderWidget(
  $child, $context)` (`getContext()` is null while detached: return `[]`).
  `postRender(array $lines, RenderContext $context)` rewrites the finished
  box (padding and border included; cached like `render()`), with
  static `AnsiUtils::walkCells(string $line): \Generator` and
  `sliceToWidth(string $line, int $startCol, int $length): string`.
  `$tui->getWidgetRect($widget)` gives where it was last drawn.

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
  `Key::ctrl('w')`, never raw escape sequences. Unknown keys or modifiers
  (`cmd+s`, `ctrl+pageup`) throw an `InvalidArgumentException` from
  `new Keybindings()`. `super`, `hyper` and `meta` only match on
  Kitty-protocol terminals; the macOS Option key is `alt+`, not `meta+`.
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

- Report state to the terminal (OSC 7501, ignored where unsupported):
  `$tui->getTerminal()->setProgramStatus(new ProgramStatus(ProgramState::
  Working, 'Deploying', app: 'deploy'))`. Each report replaces the last, so
  always pass `app`; report `Done`/`Error` before exiting.
  `clearProgramStatus(?$id)`.

## Tests

- `new Tui(terminal: $terminal = new VirtualTerminal(80, 24))`, `add()`, then
  `start()` (not `run()`, which blocks). `$terminal->simulateInput('hello')`
  sends one `InputEvent` per key; `$tui->processRender()` draws.
- Read the screen through a `ScreenBuffer(80, 24)`: `write($terminal->getOutput())`,
  then assert on the string from `getScreen()`; `processRender()` must run
  between `simulateInput()` and that read.

Unit-test a widget with `$widget->render(new RenderContext(40, 24))`.

Namespaces: `Key` (`Input`), `TickEvent` (`Event`), `Direction`, `Padding`, `Border` (`Style`), `RenderContext` (`Render`), `AbstractWidget`, `FocusableInterface`, `FocusableTrait`, `KeybindingsTrait`, `SettingItem` (`Widget`), `TabItem`, `TabPosition` (`Widget`), `MultiSelectEvent` (`Event`), `AnsiUtils` (`Ansi`), `ProgramStatus`, `ProgramState` (both in the `Terminal\ProgramStatus` namespace), all under `Symfony\Component\Tui`.

https://symfony.com/doc/8.2/tui/index.html
