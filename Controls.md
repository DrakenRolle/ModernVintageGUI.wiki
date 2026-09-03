# Controls

Every control in the framework. For the rules behind sizes and positions see
[Layout and Scaling](Layout-and-Scaling); for events, focus and depth see
[Input, Focus and Rendering](Input-Focus-and-Rendering).

* [CustomDialogElement](#customdialogelement)
* [UIControl](#uicontrol)
* [RectangleControl](#rectanglecontrol)
* [TextLabelControl](#textlabelcontrol)
* [ButtonControl](#buttoncontrol)
* [ContextMenuControl and ContextMenuItem](#contextmenucontrol-and-contextmenuitem)
* [TitleBarControl](#titlebarcontrol)

---

## CustomDialogElement

The root of a tree and the thing that owns a surface, a texture and a place on screen. Children are
laid out in dialog local space with the root at 0/0, which is the space the Cairo surface is drawn
in; the dialog itself then moves to its position on screen.

```csharp
var dialog = new CustomDialogElement(capi, "myDialog", "My Title");
dialog.Children.Add(new TextLabelControl("Hello"));
dialog.Show();
```

| member | meaning |
|---|---|
| `Show()` / `Hide()` / `Toggle()` | lays out, registers with the `UIManager` and draws |
| `ShowAt(x, y)` | opens at a screen position instead of centered |
| `Refresh()` | redraws the surface without laying out again |
| `PerformLayout()` | full layout pass, picks up the current GUI scale |
| `AutoCenter` | re-center on every layout. Off for anything positioned by its opener |
| `DrawsBackground` | the vanilla dialog background. Off gives a transparent surface |
| `IsModal` | swallow clicks on the dialog background too (default on) |
| `CloseOnOutsideClick` | dismiss when a button goes down outside. What makes a popup a popup |
| `PrefersUngrabbedMouse` | keep the cursor free while open (default on) |
| `IsFocused` | set by the `UIManager`; decides whether the dialog draws above vanilla |
| `CloseOnEscape` | close on Escape (default on). Off also stops the key being consumed |
| `FocusedControl` | the control inside this dialog that receives keys, or null |
| `FocusControl(c)` | move the keyboard focus. Pass null to take it away from everything |
| `MoveFocus(backwards)` | what Tab and Shift+Tab do; false when nothing is focusable |
| `Layer` | `Normal` or `Overlay`, fixed at construction |
| `CaptureMouse()` / `ReleaseMouseCapture()` | see [Mouse capture](Input-Focus-and-Rendering) |

`Layer` has to be a constructor argument: the game sorts its renderer list when a renderer is
registered and never re-sorts it.

The constructor forces `Padding = 10`. Set it to 0 when the dialog has a title bar, and wrap the
content in a padded container instead - see [TitleBarControl](#titlebarcontrol).

**Dispose it.** The constructor registers renderers with the game; dropping a dialog without
`Dispose()` leaks those and its GL texture.

---

## UIControl

The base class. Useful members beyond the layout ones already covered:

| member | meaning |
|---|---|
| `Children` | observable; adding or removing relays out and redraws the dialog |
| `Parent`, `Dialog` | set by the layout. `Dialog` is null while a subtree is detached |
| `Name` | free-form, yours to use as an id |
| `IsAutoSize` | size follows content instead of an assigned `Size` |
| `LayoutScale` | device pixels per author unit, taken from the root |
| `GetScreenPosition()` | dialog local position plus the dialog position |
| `ContainsLocalPoint(x, y)` | bounds test in dialog local space |
| `PerformLayout()` | full pass, call it on a root |
| `IsFocusable` | in the tab order and clickable into focus. Off by default |
| `HasKeyboardFocus` | read-only; owned by the dialog's `FocusControl` |
| `WantsAllKeyboardInput` | override to take every key while focused, e.g. a text field |
| `PerformClick()` | raise `Clicked` without a mouse - what Enter and Space do |

Events: `Clicked`, `Enter`, `Exit`, `MouseDown`, `MouseUp`, `MouseMove`, `MouseWheel`, `KeyDown`,
`KeyUp`, `GotFocus`, `LostFocus`. Mouse coordinates in the arguments are screen coordinates, while
`Position` and `Size` are dialog local.

Building a subtree before adding it to a dialog is fine - `Dialog` simply returns null until it is
attached, and the layout wires everything up on the next pass.

Property changes are **not** observed. After changing text or a colour, call `Dialog?.Refresh()`.

---

## RectangleControl

A box: background fill, per-side borders, optional rounded corners and a Gaussian blur on the
border area. Doubles as the general purpose container, since any control can hold children.

```csharp
var panel = new RectangleControl(
    borderWidth: 2,
    borderColor: new ElementColor(0.0, 0.0, 0.0, 0.5),
    backgroundColor: new ElementColor(GuiStyle.DialogStrongBgColor));

panel.InsideOrientation = Orientation.Top;
panel.Padding = 10;
```

| property | meaning |
|---|---|
| `BackgroundColor`, `BorderColor` | `ElementColor`, constructible from bytes, doubles or a `double[]` |
| `BorderWidth` | stroke width in author units |
| `RoundedCorners` | corner radius; 0 draws square borders |
| `HiddenBorders` | array of `RectangleBorderStyle` sides to leave out |
| `BlurRange`, `BlurEdgeWidth` | blurs the drawn border area, how the embossed look is made |

The blur reads the pixel buffer directly, so a control tree always has to be drawn at the origin of
its own surface. Compositing several trees onto a shared canvas with a context transform smears the
blur across the neighbours.

---

## TextLabelControl

Measures itself from its text and font and draws a single line, or wrapped text when `WordWrap` is
on.

```csharp
var label = new TextLabelControl(
    text: "in between",
    fontName: GuiStyle.StandardFontName,
    fontSize: 16,
    textColor: new ElementColor(GuiStyle.DialogDefaultTextColor),
    orientation: TextOrientation.MiddleLeft,
    padding: 5);
```

`Orientation` here is a `TextOrientation` - `Left`, `Center`, `Right` and the nine
`Top`/`Middle`/`Bottom` combinations - and it hides the inherited `Orientation` on purpose.

Text is measured with `TextExtents.XAdvance`, not `Width`: `Width` is the inked bounding box and
leaves out the side bearings, which makes the box too narrow for the text it holds.

---

## ButtonControl

A composite of a `RectangleControl` for the frame, two more for the embossed light and dark edges,
and a `TextLabelControl` for the caption. Sizes itself to the caption unless given a fixed size.

```csharp
var save = new ButtonControl(_Name: "saveButton");
save.Text = "Save";
save.Clicked += (s, e) => capi.ShowChatMessage("Save clicked");
```

![Two stacked buttons](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-buttons.png)

With the cursor on the first one:

![The same buttons, the upper one hovered](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-buttons-hover.png)

A button is an atomic hit target - its parts never receive the events themselves - and it forces
its parts to its own size in three layout overrides, which is the pattern to copy for any composite.

It is focusable, so Tab reaches it and Enter or Space raises the same `Clicked` you subscribed to.
Focus draws a fourth overlay in the game's highlight colour rather than changing one of the
existing borders, because a button can be hovered and focused at once:

![Three buttons: plain, focused with a ring, and hovered](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-keyboard-focus.png)

For a fixed size, assign it and turn auto-sizing off. A `PointD(0, 0)` passed to a constructor makes
a control auto-sizing rather than zero sized:

```csharp
button.Size = new PointD(150, 150);
button.IsAutoSize = false;
```

---

## ContextMenuControl and ContextMenuItem

A menu that hangs on another control. The control itself is a **zero sized anchor** inside the host
tree: it costs no layout space, but the layout gives it a position, and that is where the popup goes.
The menu proper lives in its own `CustomDialogElement` in the overlay band, so it can extend past
the host dialog instead of being clipped by its surface.

Because the anchor is part of the tree, its position is recomputed by every layout pass - so
reopening the menu after the host moved or the GUI scale changed lands in the right place without
any tracking.

```csharp
var more = new ContextMenuItem("More", new List<ContextMenuItem>
{
    new ContextMenuItem("Text 1"),
    new ContextMenuItem("Text 2"),
    new ContextMenuItem("Text 3")
});

var menu = new ContextMenuControl(
    button,                                  // adds itself to the owner's children
    new List<ContextMenuItem>
    {
        new ContextMenuItem("Fixed"),
        new ContextMenuItem("Movable"),
        more
    },
    "positionMode",
    ContextMenuAnchor.BottomLeft);

button.Clicked += (s, e) => menu.Toggle();
```

![A context menu](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-context-menu.png)
![The same menu with an entry hovered](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-context-menu-hover.png)

### Reacting to a pick

Subscribe once on the menu. The event bubbles up the cascade, so picks from sub menus arrive here
too and you never have to keep a reference to a single entry:

```csharp
menu.ItemActivated += (sender, e) =>
{
    e.Item;   // the ContextMenuItem that was picked
    e.Text;   // its caption
    e.Path;   // ["More", "Text 2"] - outermost first
};
```

`sender` is the menu the entry actually belongs to, if you care about the level. There is also a
per-entry `ContextMenuItem.Activated` for the rare case where one entry is all you want.

Order on a click: `Activated`, then `ItemActivated` bubbling upwards, then the cascade closes. The
event comes **before** the close, so a handler can still inspect the open menu.

| member | meaning |
|---|---|
| `Show()` / `Hide()` / `Toggle()` | the popup |
| `HideChain()` | closes this menu and every menu it was opened from |
| `Anchor` | which corner of the owner the popup is placed at |
| `Offset` | shift from that corner, for lining up with something inside the owner |
| `Items`, `IsOpen` | |
| `CreateMenuBackground(name)` | the vanilla styled menu box, also used by the harness |

An entry with children is not a command: it opens its sub menu and never raises `Activated`.
Clicking the opener again closes the menu, because `UIManager` consumes that click for the
dismissal.

### Keyboard

An open menu owns the keyboard, so the arrow keys or Tab walk the entries, Enter picks one and
Escape closes it - one level per press in a cascade, innermost first.

Hovering an entry also moves the keyboard selection. Without that the two could point at different
entries and Enter would pick the one the player is not looking at. It is also why an entry has one
highlight fed by both states rather than one each: the mouse leaving the menu must not unlight the
entry the keyboard is on.

### Styling

Entries are deliberately **not** buttons. Vanilla menu entries are flat text rows on the shared menu
background, drawn by `GuiElementListMenu` - no border, no emboss, no shadow. The values come
straight from there:

| | value |
|---|---|
| row height | 30 unscaled, independent of the text size |
| text | `sans-serif` 16, `#e9ddce`, left aligned, indent 5 |
| hover | `#a88b6c` across the full row at alpha **0.5** |
| box | `#403529` solid, border `rgba(0,0,0,0.5)` at width 2 |

---

## TitleBarControl

Title, burger menu, close cross - and the handle the dialog is dragged by.

```csharp
dialog.Padding = 0;                                   // the bar has to reach the edges

var titleBar = new TitleBarControl("My Title");
dialog.Children.Add(titleBar);

var content = new RectangleControl();                 // padded container for everything else
content.InsideOrientation = Orientation.Top;
content.Padding = 10;
dialog.Children.Add(content);
```

![A dialog with a title bar](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-title-bar.png)

The bar spans the full width of its parent. Put it in a dialog with `Padding = 0` and wrap the
content below it in a padded container - otherwise the dialog padding insets the bar and it no
longer reaches the edges the way vanilla does.

| member | meaning |
|---|---|
| `Title` | |
| `IsMovable` | drag the dialog by the bar. Also switches `AutoCenter` off, and back on when cleared |
| `CloseRequested` | raised by the cross. Hides the dialog when nothing handles it |
| `Menu` | the Fixed / Movable menu behind the burger, built on first use |

Clicks are dispatched by region: the cross closes, the burger opens the menu, the rest of the bar is
drag surface. Dragging keeps a strip of the dialog on screen so it cannot be pulled out of reach.

Drawn to match `GuiElementDialogTitleBar` step for step, including its quirks: the light inset
stroke is in raw pixels while everything around it scales, and the soft edge comes from blurring the
surface after the stroke rather than from a gradient. The two icons are drawn by the game's own
`IconUtil`, so they are the same shapes vanilla uses rather than a lookalike.

---

`UIManager`, which routes input into these controls and decides which dialog is on top, is
described under [Input, Focus and Rendering](Input-Focus-and-Rendering).
