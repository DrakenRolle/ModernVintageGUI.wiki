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
* [CheckboxControl](#checkboxcontrol)
* [TextInputControl](#textinputcontrol)
* [ProgressBarControl](#progressbarcontrol)
* [TabsControl](#tabscontrol)
* [ImageControl](#imagecontrol)
* [ColorPickerControl](#colorpickercontrol)
* [DropdownControl and DropdownItem](#dropdowncontrol-and-dropdownitem)
* [ItemTypeSelectorControl](#itemtypeselectorcontrol)
* [PixelCanvasControl](#pixelcanvascontrol)
* [InventoryGridControl and ItemSlotControl](#inventorygridcontrol-and-itemslotcontrol)
* [PopupHost](#popuphost)
* [GuiIcons](#guiicons)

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
`Dispose()` leaks those and its GL texture. Disposing it also disposes every control in the tree
that has something to let go of - a dropdown owns a popup, a pixel canvas owns an image the size of
itself - so the tree is the dialog to look after and not each control in it. Disposing one of them
by hand as well is harmless.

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

### Clipping and scrolling

Any container can cut what its children draw at its own edge, and grow a vanilla styled scrollbar
on either axis:

```csharp
panel.Size = new PointD(300, 200);
panel.IsAutoSize = false;
panel.EnableVerticalScrollbar = true;   // switches ClipsChildren on with it
```

| member | meaning |
|---|---|
| `ClipsChildren` | cut children at the **padding box**. On by itself for a fixed size viewport |
| `EnableVerticalScrollbar`, `EnableHorizontalScrollbar` | the bars, dragged or turned by the wheel |
| `ScrollOffset`, `MaxScrollOffset` | how far the content is moved, in device pixels |
| `ContentSize`, `ViewportSize` | what the children measured to, and what is on screen of it |

Switching a bar on switches clipping on, because scrolling without it just draws the content over
whatever surrounds the container. Switching the last bar off again does **not** switch clipping off:
it may have been wanted on its own.

The children live in the viewport rather than the whole padding box, so the strip a bar occupies is
not theirs to be stretched into. The container still measures its content in full - that measurement
is what tells it whether there is anything to scroll - so a scrolling container needs a size of its
own: an auto-sizing one grows to fit its content and there is nothing left to scroll.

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

A button is an atomic hit target - its parts never receive the events themselves - and it sizes
and places its parts in one `LayoutParts()` called from all three layout overrides, which is the
pattern to copy for any composite. One method rather than three copies: the three passes have to
agree on where the caption sits, and three copies of that arithmetic are three chances to disagree.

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

### An icon on a button

```csharp
var button = new ButtonControl(_Name: "open");
button.Text = "Open a menu";
button.IconName = GuiIcons.MenuIcon;              // one of the game's own icons
button.IconAsset = new AssetLocation("mymod:textures/icons/gear.svg");   // or your own SVG
```

| property | meaning |
|---|---|
| `IconName` | a name from [GuiIcons](#guiicons). Unknown names draw nothing and warn once |
| `IconAsset` | an SVG from your mod, drawn instead of `IconName` when both are set |
| `UnscaledIconSize` | a fixed icon size. 0, the default, derives one from the button |
| `IconHeightFraction` | that derived size, as a share of the button height. 0.6 |
| `UnscaledIconInset` | room left of the icon and between icon and caption |
| `ShowEmboss` | the raised light and dark edges. Off leaves the plain frame |

Icon and caption are centred **together**, not each in its own half: the pair is measured, the pair
is placed, so a button with an icon still looks centred. Which is worth spelling out, because it is
where this went wrong twice. `base.CalculateAllPositions()` ends in `NormalizeChildrenByDelta()`,
which overwrites a child's **size** but not its position - so a caption given a narrower box to
centre itself in gets its full width back afterwards and ends up drawn off to one side. The caption
keeps the full width and only its `Position` is shifted, which survives that pass.

`ShowEmboss = false` is what a dense panel wants. The vanilla emboss is a light stroke around every
button, and a dozen of them in a small space is a grid of white lines - the first thing a mod
developer looking at a packed dialog asked to be able to turn off.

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

## CheckboxControl

A box the player switches on and off, with an optional caption beside it.

```csharp
var box = new CheckboxControl("Show advanced options", isChecked: true);
box.CheckedChanged += (s, isChecked) => settings.ShowAdvanced = isChecked;
```

| member | meaning |
|---|---|
| `IsChecked` | setting it raises `CheckedChanged` too, so code and clicks look the same to a handler |
| `Text` | the caption. Empty leaves a bare box |
| `CheckedChanged` | `EventHandler<bool>` |

Drawn the way `GuiElementSwitch` draws itself: a sunken square, and when it is on an inner square
filled with the water pattern the game uses for exactly this. The whole control is the hit target,
caption included - a checkbox whose label does not toggle it is a small daily annoyance.

---

## TextInputControl

A single line field: a search box, a name, a number.

```csharp
var search = new TextInputControl(_Name: "search");
search.PlaceholderText = "Search items...";
search.TextChanged  += (s, text) => Filter(text);
search.EnterPressed += (s, text) => Submit(text);
```

| member | meaning |
|---|---|
| `Text` | setting it puts the caret at the end and raises `TextChanged` |
| `PlaceholderText` | shown greyed while the field is empty |
| `MaxLength` | 0 for no limit |
| `IsPassword` | draw dots instead of the characters |
| `CharacterFilter` | `Func<char, bool>`; return false to reject a character. Digits only, say |
| `TextChanged`, `EnterPressed` | both `EventHandler<string>` |

Characters arrive through `UIControl.KeyPress`, which exists only because of
`ClientMainKeyPressPatch` - the game does not offer typed characters to anything that is not one of
its own dialogs. `KeyDown` is not a substitute: it carries a raw key code, so it cannot tell an "a"
from an "A" and cannot produce an umlaut at all. See
[Input, Focus and Rendering](Input-Focus-and-Rendering) for the patch.

The field asks for every key while it is focused (`WantsAllKeyboardInput`), so typing an E does not
open the inventory in the middle of a word. Escape still leaves.

Not there yet: selecting a range, cut and paste, and a blinking caret. The caret is solid on
purpose - blinking means redrawing the dialog surface twice a second for a two pixel bar.

---

## ProgressBarControl

A bar that fills up: a furnace burning down, a recipe in progress, a loading step.

```csharp
var bar = new ProgressBarControl(_Name: "burn");
bar.Min = 0;
bar.Max = burnDurationSeconds;
bar.Text = "Burning";
bar.Value = remaining;
```

| member | meaning |
|---|---|
| `Value` | clamped into `Min`..`Max`; raises `ValueChanged` |
| `Min`, `Max`, `Fraction` | the range, and where the bar stands in it as 0..1 |
| `BarColor` | the fill. The game's health red by default |
| `RightToLeft` | fill from the other end, for something draining |
| `Text` | drawn centred over the bar. Empty draws none |

Drawn like `GuiElementStatbar` - a dark trough with a raised bevel and a filled bar over the part
that is done - because that is the bar players already read as "how far along is this".

Nothing here polls. Set `Value` from a tick listener or from the change events of whatever it is
measuring: a control that reads the world every frame keeps redrawing a dialog nobody is looking at.

---

## TabsControl

A row of tabs with one page showing at a time.

```csharp
var tabs = new TabsControl();
tabs.AddTab("Input", inputPanel);
tabs.AddTab("Output", outputPanel);
tabs.SelectionChanged += (s, e) => capi.ShowChatMessage("Now on " + e.Page.Caption);
```

| member | meaning |
|---|---|
| `AddTab(caption, content)` | returns the `TabPage`. `content` may be null |
| `Tabs`, `SelectedIndex`, `SelectedTab` | |
| `Select(index)` | what a click does, from code |
| `SelectionChanged` | `TabSelectedEventArgs` with `Page` and `Index` |

The pages belong to the control, which is the part that makes it worth having: adding a tab and
adding what is on it is one call, and showing and hiding them is then nobody's job. A caller who
wants the pages arranged somewhere else can still have that - pass null content and listen on
`SelectionChanged`.

---

## ImageControl

An SVG icon or a texture from any mod's assets, scaled into the space it is given.

```csharp
var logo = new ImageControl(new AssetLocation("mymod:textures/gui/logo.svg"));
logo.Size = new PointD(64, 64);
logo.IsAutoSize = false;

var gear = new ImageControl(_Name: "gear") { IconName = GuiIcons.MenuIcon };
```

| property | meaning |
|---|---|
| `Asset` | the file to draw. Wins over `IconName` |
| `IconName` | a name from [GuiIcons](#guiicons) - one of the game's own icons |
| `IconColor` | icons are drawn in a single colour, so this is it |
| `Fit` | `Contain` (default), `Cover`, `Fill` or `None` |
| `Opacity` | 0 to 1 |

A broken or missing icon draws nothing and is remembered as broken rather than being retried every
frame. This is not caution for its own sake: `IconUtil.DrawIconInt` runs whatever renderer another
mod registered under that name, and one of the game's own - the waypoint map layer's - throws when
it is asked to draw outside the map. An icon gallery that walks every registered name would take the
client down with it.

---

## ColorPickerControl

A square for saturation and brightness, a strip of hues beside it, and a swatch showing what came
out.

```csharp
var picker = new ColorPickerControl(_Name: "tint");
picker.SelectedColor = new ElementColor(0.2, 0.6, 1.0, 1.0);
picker.ColorChanged += (s, color) => preview.BackgroundColor = color;
```

| member | meaning |
|---|---|
| `SelectedColor` | setting it moves the marks to match |
| `Hue`, `Saturation`, `Brightness` | the same pick as three 0..1 numbers |
| `ColorChanged` | `EventHandler<ElementColor>` |
| `FromHsv`, `ToHsv` | static, for storing a colour as numbers |

Pressing inside either part captures the mouse, so a drag keeps working when the cursor leaves the
control - letting go of a colour halfway through because the pointer slipped over the edge is what
makes a picker feel broken.

Mouse coordinates in the event arguments are **screen** coordinates while `Position` and `Size` are
dialog local, and a hit test that forgets to convert simply never matches. Worth repeating here
because it is the bug this control shipped with: the picker drew correctly and ignored every click.

---

## DropdownControl and DropdownItem

A closed box showing the current selection, and a list that opens under it. Entries can be text,
text with an icon, or an item stack.

```csharp
var dd = new DropdownControl(_Name: "mode");
dd.PlaceholderText = "Pick a mode";
dd.SetItems(new[]
{
    new DropdownItem("Fastest", value: Mode.Fast),
    new DropdownItem("Cheapest", value: Mode.Cheap, iconName: GuiIcons.Dice)
});

dd.SelectionChanged += (s, e) => Apply((Mode)e.Value!);
```

An item picker is the same control with stacks instead of strings:

```csharp
dd.SetItems(stacks.Select(stack => new DropdownItem(stack)));
dd.MaxVisibleItems = 8;                  // scroll after eight rows
```

| member | meaning |
|---|---|
| `SetItems(items)` | replaces the entries. Keeps the selection if that entry is still in the list |
| `Items`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedStack` | |
| `Select(index)`, `SelectByValue(value)` | |
| `PlaceholderText` | shown in the closed box while nothing is selected |
| `MaxVisibleItems` | rows before the list scrolls. 0 = unlimited |
| `MaxListHeight` | the same limit in author units. 0 = unlimited. The stricter of the two wins |
| `RowStyle` | `Auto`, `Menu` or `ItemList` |
| `Open()`, `Close()`, `Toggle()`, `IsOpen` | |
| `SelectionChanged` | `DropdownSelectionEventArgs` with `Item`, `Index` and `Value` |

Whatever those limits are set to, the list is still cut down to what fits on the screen when it
opens - a popup taller than the window cannot be placed anywhere sensible.

### The two row styles

`Auto`, the default, gives a list built from item stacks the handbook look and everything else the
menu look. Both sets of measurements are taken from the game rather than chosen:

| | `Menu` | `ItemList` |
|---|---|---|
| from | `GuiElementListMenu` | the survival handbook's Blocks and Items page |
| row height | 30 | 25 plus 4 above and below |
| row spacing | 0 | 10 |
| icon | only where there is one | always a column, 25 wide |

An item is drawn at the slot ratio the game uses - a stack renders larger than its nominal size, so
asking for the row height gives an icon that overflows the row. `ItemList` asks for
`rowHeight * 25.6/48`, the ratio between vanilla's item size and its slot size, which is what makes
the icon sit inside the row instead of on top of it.

The highlight covers the whole row, icon and caption both, and bleeds over the item's margin to do
it. A highlight that stops at the text is the one thing a mod developer looking at this called out.

### Item entries

`new DropdownItem(stack)` takes its caption from the stack and brings the game's own item tooltip
with it - the entry implements `IItemTooltipSource`, so hovering it shows what hovering the item in
a chest shows. Stack sizes are not drawn: an entry is a type on offer, not an amount held.

The list is a `CustomDialogElement` of its own in the overlay band, for the same reason a context
menu is - see [PopupHost](#popuphost).

---

## ItemTypeSelectorControl

A slot that picks an item **type** rather than holding an item: a filter, a recipe output, "what
should this machine make".

```csharp
var picker = new ItemTypeSelectorControl(_Name: "filter");
picker.SetTypes(ItemTypeSelectorControl.CollectVariants(capi, new AssetLocation("game:plank")));
picker.AllowEmpty = true;
picker.SelectionChanged += (s, e) => SetFilter(e.Code);
```

| member | meaning |
|---|---|
| `SetTypes(stacks)` / `SetTypes(collectibles)` | the types on offer |
| `SelectedItemType`, `SelectedCode`, `SelectedCollectible`, `SelectedIndex` | |
| `Select(index)`, `SelectByCode(code)` | |
| `AllowEmpty`, `EmptyText` | offer an entry that clears the pick. Off by default |
| `MaxVisibleItems`, `MaxListHeight` | as on the dropdown |
| `CollectVariants(capi, baseCode)` | static: every variant of one block or item |
| `SelectionChanged` | `ItemTypeSelectedEventArgs` with `Stack` and `Code` |

`SelectedCode` is what a mod usually stores and reloads - an `AssetLocation` survives a restart,
an `ItemStack` does not.

It looks like an inventory slot on purpose - that is what a player reads as "an item goes here" -
but nothing can be dropped into it and nothing taken out. The square really **is** an
`ItemSlotControl`, so the frame, the hover ring and the tooltip are the real ones; what it holds is
a dummy slot.

That it is its own control rather than a mode of `ItemSlotControl` is deliberate. A slot's whole job
is to be one end of a stack move, and a type picker is not one. Giving a real slot a mode in which
its inventory is a fiction is exactly how a grid ends up conjuring items - the two want different
things and only share a look.

---

## PixelCanvasControl

A grid of coloured pixels the player can paint in, in the spirit of r/place.

```csharp
var canvas = new PixelCanvasControl(columns: 32, rows: 32, unscaledPixelSize: 8);

canvas.SetPixel(4, 2, new ElementColor(220, 60, 60, 255));

canvas.DrawMode = true;                                  // let the player paint
canvas.DrawColor = new ElementColor(60, 120, 220, 255);
canvas.PixelPainted += (s, e) => Send(e.X, e.Y, e.Color);
```

| member | meaning |
|---|---|
| `Columns`, `Rows` | the size of the canvas in pixels |
| `UnscaledPixelSize` | how wide one of them is, in author units |
| `PixelSize` | what that comes to in screen pixels: whole pixels, never below one |
| `Resize(columns, rows)` | keeps what still fits |
| `SetPixel(x, y, colour)`, `GetPixel(x, y)` | one pixel; out of range is ignored, not thrown at |
| `SetPixels(x, y, block)` | a rectangle, indexed `[row, column]` the way a picture reads |
| `SetPixels(colours)`, `ToArray()` | the whole canvas as one row major array, for sending it somewhere |
| `Fill(colour)`, `Clear()` | |
| `TryGetPixelAt(screenX, screenY, out x, out y)` | which pixel a point on the screen is over |
| `SetPixelAtScreen(screenX, screenY, colour)` | |
| `DrawImage(asset, x, y, width, height)` | stamp an image, scaled down to that many pixels |
| `DrawIcon(name, x, y, width, height, colour)` | the same for one of the game's [icons](#guiicons) |
| `DrawMode`, `DrawColor`, `PaintButton` | painting by the player. Off by default; the right button |
| `ShowGrid`, `GridColor` | lines between the pixels, drawn only while there is room for them |
| `PixelPainted` | every pixel that changed, with `ByPlayer` saying who changed it |
| `SetHighlight`, `HighlightAreaAt`, `ClearHighlight` | an outline around an area - see below |
| `GetArea(x, y, colorSensitive)`, `AreConnected(pixels)` | which pixels belong together |
| `ToImageSurface(scale)`, `SavePng(path, scale)`, `ToArgb()` | the picture, out |

A pixel is `UnscaledPixelSize` author units across, so it grows with the GUI scale like everything
else - down to a floor of **one screen pixel**, because below that it is not a pixel any more. It is
also rounded to whole screen pixels: a fractional size has Cairo smear one canvas pixel across two
screen ones, and the whole point of this control is that they stay square and hard edged.

### Outlining an area

```csharp
canvas.HighlightColor = new ElementColor(255, 240, 150, 255);   // changeable at any time
canvas.HighlightAreaAt(x, y);                                   // outline what the mouse is over
```

| member | meaning |
|---|---|
| `SetHighlight(pixels, colorSensitive)` | outline this set. false, and nothing changes, when it does not hang together |
| `HighlightAreaAt(x, y, colorSensitive)` | `GetArea` and `SetHighlight` in one, for a hover |
| `ClearHighlight()`, `HasHighlight`, `HighlightedArea` | |
| `HighlightColor` | changing it repaints straight away |
| `UnscaledHighlightWidth` | how thick the line is. Never thicker than a third of a pixel |
| `GetArea(x, y, colorSensitive)` | the area a pixel belongs to |
| `AreConnected(pixels)` | static: whether a set hangs together at all |

The pixels of an area have to **hang together edge to edge**. Two that meet only at a corner are
two areas - which is the same rule the outline is drawn by, so a diagonal line is a row of single
pixels and looks like one. Colour does not come into it unless you ask for `colorSensitive`, and
then every pixel of the area has to be the same colour as well.

The line runs along the **inside** of the area's border, and there are no lines between two pixels
of it: for every pixel, only the sides facing out of the area are drawn. Twenty pixels come out as
one shape rather than twenty squares, and that falls out of the rule instead of needing a pass to
rub the inner lines out afterwards.

The fiddly part is where the segments end. Where two drawn sides meet at a corner of the area, both
stop at the inset and meet exactly; where a side carries on into the next pixel of the area, the
line runs to the pixel boundary so the two join seamlessly. Get that wrong and the outline has
either notches at its corners or stubs poking inwards.

`SetHighlight` refuses a set with a gap in it rather than drawing a broken outline, and leaves the
one that was there.

### Finding an area

```csharp
Vec2i[] line = canvas.GetArea(x, y);                          // the red line under the mouse
Vec2i[] blob = canvas.GetArea(x, y, colorSensitive: false);   // everything painted that touches it
```

`GetArea` walks out from one pixel over its neighbours. Colour sensitive - the usual case - it
takes pixels of the same colour, so pointing at one pixel of a red line gives back the whole line
and nothing else. Colour blind it takes anything painted at all, so pointing at a drawing on an
empty canvas gives back the drawing.

### Getting the picture out

```csharp
using ImageSurface image = canvas.ToImageSurface(scale: 4);   // yours to dispose
canvas.SavePng("canvas.png", scale: 8);
int[] raw = canvas.ToArgb();
```

`ToImageSurface` gives a fresh image - not the one the control draws from - so keeping it, saving
it or handing it to `capi.Gui.LoadCairoTexture` cannot pull the canvas out from under itself. The
scale is whole pixels and nearest neighbour, so a canvas exported at 8 is the same picture with fat
square pixels rather than a blurred one.

### What it costs to draw

The colours live in an array and are blitted as **one image** scaled with a nearest neighbour
filter, not as one rectangle per pixel. That is what makes a large canvas affordable: a 200x200
canvas is forty thousand rectangles per redraw the other way round, and a dialog redraws whenever
anything in it changes.

The image is only rebuilt from the array when a pixel actually changed, and painting a pixel the
colour it already is changes nothing - which is also what keeps a stroke from redrawing the dialog
once per report of the mouse.

### Painting

`DrawMode` is off by default, so a canvas that is only showing something cannot be scribbled on.
With it on, holding `PaintButton` - the right one, leaving the left for whatever the dialog around
it wants - paints, and dragging keeps painting.

A drag paints **every pixel between two reports of the mouse**, not only the ones the cursor was
seen at. A mouse moving quickly reports a handful of positions a second, and painting only those
leaves a dotted line with holes in it - which reads as a slow computer rather than as a bug, and so
never gets reported. The stroke also captures the mouse, so leaving the canvas and coming back is
one stroke and not two.

`PixelPainted` tells you `ByPlayer`. A canvas shared over the network needs that difference: what
the player did here has to be sent, and what arrived from the server must not be sent straight back.

### Stamping images and icons

```csharp
canvas.DrawImage(new AssetLocation("mymod:textures/gui/logo.png"), x: 2, y: 2, width: 12, height: 12);
canvas.DrawIcon(GuiIcons.Dice, x: 20, y: 2, width: 8, height: 8, ElementColor.White);
```

The scaling is Cairo's, so a picture reduced to twelve pixels across looks reduced rather than
thrown away. Transparent parts leave what was underneath: a stamp composites, it does not replace
the rectangle it lands in.

Both need a client, so both return false while the control is not in a dialog that has been shown -
and both are guarded, because an icon is drawn by whoever registered it and that can be another mod.

---

## InventoryGridControl and ItemSlotControl

A grid of slots onto a **real** inventory, and the single slot it is built from. Because the
inventory is real, the whole page on [Inventories](Inventories) is about what that means and how to
own one - this is the control side of it.

```csharp
var grid = new InventoryGridControl(columns: 6, _Name: "crate");
grid.SetInventory(ModInventoryAccess.ForBlock(capi, pos, be.Inventory));

grid.ItemPutIn += (s, e) => capi.ShowChatMessage(e.After.GetName() + " went in");
```

| member | meaning |
|---|---|
| `Columns`, `Rows`, `Slots` | |
| `SetSlotCount(n)` | slots without an inventory behind them, for a layout probe |
| `SetInventory(access)` | bind it to an inventory. See [Inventories](Inventories) |
| `Inventory` | what it is bound to, or null |
| `SingleSlot(name)` | static: the 1x1 case, with its own inventory |
| `maxSlotStackSize` (ctor) | how much one slot of that inventory holds, on top of the maximum the item itself has. 0 = no cap |
| `InternalInventoryName(dialog, control)` | the id a grid derives for an inventory of its own |
| `UnscaledInset` | the room the outermost hover rings need. Part of the content, not padding |
| `SlotClicked`, `SlotEnter` | the mouse on a slot, with the `ItemSlotControl` and the index |
| `SlotChanged`, `ItemPutIn`, `ItemTakenOut` | what actually moved. See [Inventories](Inventories) |

`ItemSlotControl` draws one slot: the vanilla frame, the stack, its count, and the hover ring.

| member | meaning |
|---|---|
| `Slot` | the `ItemSlot` it shows |
| `IsHighlighted` | the ring, for marking a slot from code |
| `SlotIndex` | its place in the inventory |
| `UnscaledSlotSize`, `UnscaledSlotPadding`, `UnscaledItemSize` | 48, 3 and 25.6, from the game |
| `UnscaledHighlightReach` | how far the ring reaches past the slot, stroke included |

It implements `IItemTooltipSource`, which is what puts the game's own item tooltip on it.

The item and its count are **not** drawn on the dialog surface. They are stacks, so they are drawn
per frame in `GenerateInteractiveRenderData` at a depth above the surface - the frame is on the
surface, what sits in it is not. Depth is also why the count of a hovered slot used to appear over
the stack on the cursor: the game draws a stack size 100 units nearer than its stack, so the carried
one has to clear that by more than 100. The constants that keep those layers apart are on
`CustomDialogElement` and listed under
[Input, Focus and Rendering](Input-Focus-and-Rendering).

---

## PopupHost

The panel machinery behind the context menu, the dropdown and the type selector. Reach for it when
a control of yours has to show something that must not be clipped by the dialog it lives in.

```csharp
private readonly PopupHost _popup;

_popup = new PopupHost(owner: this, content: _listBox, name: Name, padding: 1);

_popup.Open();     // false when the control is not in a shown dialog yet
_popup.Close();
```

| member | meaning |
|---|---|
| `Open()`, `Close()`, `Toggle()`, `IsOpen` | |
| `Dialog` | the `CustomDialogElement` behind it, once opened at least once |
| `Opened` | raised after the panel is shown and placed |

The panel is a dialog of its own in the overlay render band rather than a child of the host, and
that is the whole point: a panel drawn inside its host is clipped by the host's surface, so a list
opening at the bottom edge of a dialog is cut off exactly where it needs the room. `Open()` places
it under the owner, or above it when there is no room below.

The content stays yours. Fill it and resize it while the panel is closed, then show it again.

The `padding` argument is not cosmetic: a frame drawn with a stroke has half of that stroke outside
its own box, and without room for that half the popup surface clips it away.

---

## GuiIcons

The game's icons, by name, for `ButtonControl.IconName` and `ImageControl.IconName`.

```csharp
button.IconName = GuiIcons.MenuIcon;    // a constant, so a typo is a build error

GuiIcons.Register(capi, "gear", new AssetLocation("mymod:textures/icons/gear.svg"));
button.IconName = "gear";
```

| member | meaning |
|---|---|
| constants | shortcuts for the built-in names - `Apple`, `Dice`, `MenuIcon`, ... |
| `Register(capi, name, svg)` | add one of your own from an SVG asset |
| `Register(capi, name, renderer)` | or from a draw method, for something computed |
| `BuiltIn` | the game's own names, found by reflection over `IconUtil`'s `Draw*_svg` methods |
| `Available(capi)` | those plus everything anyone has registered |
| `Exists(capi, name)`, `IsCustom(capi, name)` | |

It is a shortcut, not a gate. `Exists` never stops an icon being drawn - a name it does not know is
still handed to the game, because another mod may have registered it after this list was taken.
Nothing here has to be extended to use a new icon: `IconUtil.CustomIcons` is a public dictionary and
`Register` writes into it, which is the same door the game uses for its own.

An unknown name warns **once** into the log rather than every frame. `DrawIconInt` fails silently,
so without that warning a mistyped icon name looks like a control that simply refuses to draw one.

---

`UIManager`, which routes input into these controls and decides which dialog is on top, is
described under [Input, Focus and Rendering](Input-Focus-and-Rendering).
