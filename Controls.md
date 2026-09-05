# Controls

Every control in the framework. For the rules behind sizes and positions see
[Layout and Scaling](Layout-and-Scaling); for events, focus and depth see
[Input, Focus and Rendering](Input-Focus-and-Rendering).

Each control ends with three tables - **Properties**, **Methods** and **Events** - listing
everything it declares itself. What a control inherits is not repeated there, so read them on top
of [UIControl](#uicontrol), which every control derives from.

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
* [ListRowControl](#listrowcontrol)
* [ListViewControl and ListViewItem](#listviewcontrol-and-listviewitem)
* [DetailViewControl](#detailviewcontrol)
* [ItemListViewControl](#itemlistviewcontrol)
* [TreeViewControl and TreeNode](#treeviewcontrol-and-treenode)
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

`Layer` has to be a constructor argument: the game sorts its renderer list when a renderer is
registered and never re-sorts it.

The constructor forces `Padding = 10`. Set it to 0 when the dialog has a title bar, and wrap the
content in a padded container instead - see [TitleBarControl](#titlebarcontrol).

**Dispose it.** The constructor registers renderers with the game; dropping a dialog without
`Dispose()` leaks those and its GL texture. Disposing it also disposes every control in the tree
that has something to let go of - a dropdown owns a popup, a pixel canvas owns an image the size of
itself - so the tree is the dialog to look after and not each control in it. Disposing one of them
by hand as well is harmless.

### Properties

| property | type | meaning |
|---|---|---|
| `DialogName` | `string` | The id the dialog is registered under. Must be unique per open dialog |
| `Title` | `string` | The caption a `TitleBarControl` in the tree draws |
| `Api` | `ICoreClientAPI` | The client API the dialog was built with |
| `IsVisible` | `bool` | Whether the dialog is currently shown. Read-only; use `Show` and `Hide` |
| `MousePosition` | `Vec2i` | The last cursor position the dialog saw, in screen pixels |
| `PrefersUngrabbedMouse` | `bool` | While this dialog is open the mouse cursor is released and world interaction is suppressed. See `ClientMainUpdateFreeMousePatch` |
| `IsModal` | `bool` | Swallow clicks that land on the dialog background as well, so they do not fall through to vanilla GUIs or to the world |
| `Layer` | `DialogRenderLayer` | The render band this dialog was created in |
| `IsFocused` | `bool` | Whether this dialog currently has focus |
| `AutoCenter` | `bool` | Re-center the dialog on every layout pass |
| `DrawsBackground` | `bool` | Draw the vanilla style dialog background. Off gives a fully transparent surface, so a popup can consist of nothing but its own controls |
| `CloseOnOutsideClick` | `bool` | Close this dialog when a mouse button goes down anywhere outside of it |
| `CloseOnEscape` | `bool` | Close this dialog when Escape is pressed while it owns the keyboard |
| `MaxScreenFraction` | `PointD` | How much of the window a dialog may fill, per axis |
| `HoveredControl` | `UIControl?` | The control the cursor is on, or null when it is not on this dialog. Read only - the hover is tracked by the dialog as mouse events arrive |
| `CapturedControl` | `UIControl?` | The control that is currently receiving all mouse movement and the next release, regardless of where the cursor actually is |
| `SurfaceRenderZ` | `float` | The depth the Cairo surface was drawn at this frame, set by the renderer just before the interactive pass runs |
| `SlotItemZOffset` | `const float` | How far in front of the dialog surface a stack sitting in a slot is drawn |
| `StackSizeZOffset` | `const float` | The stack size a stack draws next to itself, relative to the stack |
| `HeldItemZOffset` | `const float` | And the stack on the cursor, which has to cover the slots and their numbers both |
| `TooltipZOffset` | `const float` | Where the vanilla item tooltip is drawn again, in front of the dialog that would otherwise hide it |
| `UnscaledMouseStackOffset` | `const double` | Where the stack on the cursor sits relative to the pointer, in author units |
| `FocusedControl` | `UIControl?` | The control inside this dialog that receives keys, or null when none does. Set by clicking a focusable control and by Tab; see `FocusControl` |

### Methods

| method | returns | meaning |
|---|---|---|
| `new CustomDialogElement(capi, _DialogName, _Title, _Layer)` | constructor | Which render band this dialog draws in |
| `RenderDialog()` | `void` | Draws the whole tree onto a fresh Cairo surface and uploads it |
| `DrawDialogBackground(context)` | `virtual void` | Paints the vanilla dialog background. Skipped when `DrawsBackground` is off |
| `Show()` | `void` | Lays out, registers with the `UIManager` and draws. Raises `Shown` |
| `Hide()` | `void` | Takes it off screen and unregisters it. Raises `Hidden` |
| `Toggle()` | `void` | Show it when hidden, hide it when shown |
| `SetPosition(x, y)` | `void` | Places the dialog at a screen position |
| `ShowAt(screenX, screenY)` | `void` | Opens the dialog at a screen position instead of centered - what a context menu wants at its anchor point |
| `PerformLayout()` | `override void` | Runs the full layout pass |
| `OnGuiScaleChanged(newScale)` | `void` | Re-lays out and redraws the dialog for a changed GUI scale while it is open |
| `CenterOnScreen()` | `void` | Centers the dialog on the screen |
| `Refresh()` | `void` | Asks for a redraw |
| `ContainsScreenPoint(screenX, screenY)` | `bool` | Screen space bounds test. The Position of the dialog is in screen coordinates while all of its descendants live in dialog local coordinates |
| `HandleMouseDown(e)` | `void` | Routes a button press into the control under the cursor |
| `CaptureMouse(control)` | `void` | Sends every further mouse event to this one control until released |
| `ReleaseMouseCapture()` | `void` | Gives the mouse back to normal routing |
| `HandleMouseUp(e)` | `void` | Routes the release, to the capturing control when there is one |
| `HandleMouseMove(e)` | `void` | Routes a move, and keeps hover state and `Enter` / `Exit` in step |
| `ClearHoverState(e)` | `void` | Sends Exit to the currently hovered control and forgets it. Used when the cursor moves somewhere this dialog no longer receives events from, e.g. onto a vanilla GUI |
| `CancelPress()` | `void` | Forgets an in-progress press without completing it as a click |
| `HandleMouseWheel(e)` | `void` | Offers a wheel tick to the control under the cursor and then, if it did not use it, to each of its ancestors in turn |
| `GenerateInteractiveRenderData(api, deltaTime)` | `override void` | Draws the controls that need the render API, and then the two things the game draws around the cursor and we would otherwise cover: the stack being carried, and the item tooltip |
| `FocusControl(control)` | `void` | Moves the keyboard focus, raising LostFocus on the old control and GotFocus on the new one. Pass null to take focus away from everything |
| `MoveFocus(backwards)` | `bool` | Moves focus to the next focusable control, or the previous one for Shift+Tab |
| `HandleKeyDown(e)` | `void` | Routes a key press: first to the focused control, then to the dialog's own bindings |
| `HandleKeyPress(e)` | `void` | A typed character on its way to the focused control |
| `HandleKeyUp(e)` | `void` | Routes a key release to the focused control |
| `Dispose()` | `void` | Unregisters the renderers, frees the texture and disposes the whole tree |
| `Dispose(disposing)` | `virtual void` | Unregisters the renderers, frees the texture and disposes the whole tree |

### Events

| event | argument | meaning |
|---|---|---|
| `Shown` | `EventArgs` | Raised after the dialog has been shown and laid out |
| `Hidden` | `EventArgs` | The counterpart, raised after the dialog has been hidden |

---

## UIControl

The base class every control derives from, so everything listed here is on every control in
the framework as well.

Mouse coordinates in the event arguments are **screen** coordinates, while `Position` and `Size`
are dialog local - a hit test that forgets to convert simply never matches.

Building a subtree before adding it to a dialog is fine - `Dialog` simply returns null until it is
attached, and the layout wires everything up on the next pass.

Property changes are **not** observed. After changing text or a colour, call `Dialog?.Refresh()`.

### Properties

| property | type | meaning |
|---|---|---|
| `StaticElementsTexture` | `LoadedTexture?` | The GL texture the dialog surface is uploaded to. Owned by the dialog |
| `Children` | `ObservableCollection<UIControl>` | Observable. Adding or removing relays out and redraws the dialog |
| `Parent` | `UIControl?` | The container this control sits in, set by the layout |
| `Dialog` | `CustomDialogElement?` | The dialog this control belongs to, or null while the control is still detached |
| `Position` | `PointD` | Where it sits, in dialog local device pixels. Written by the arrange pass |
| `Size` | `PointD` | The size this control currently occupies |
| `ExplicitSize` | `PointD` | The size that was last assigned from outside |
| `LayoutScale` | `double` | Device pixels per author unit, the same idea as GuiElement.scaled() in the vanilla GUI: everything a caller specifies - Margin, Padding, Size, FontSize, BorderWidth - is written in unscaled author units, and the layout multiplies by this on the way to device pixels |
| `ScaledMargin` | `double` | Margin in device pixels |
| `ScaledPadding` | `double` | Padding in device pixels |
| `ScaledExplicitSize` | `PointD` | The size assigned from outside, in device pixels |
| `IsAutoSize` | `bool` | Size follows the content instead of the assigned `Size` |
| `Margin` | `double` | Room kept outside the control, in author units |
| `Padding` | `double` | Room kept inside it, between its edge and its children, in author units |
| `Index` | `int` | A free-form ordering number. Stored for you; the layout goes by the order in `Children` |
| `InsideOrientation` | `Orientation` | Which way children are stacked: `Top` downwards, `Left` sideways |
| `Orientation` | `Orientation` | The control's own alignment inside its parent. Not implemented yet |
| `Name` | `string` | Free-form, yours to use as an id |
| `IsStaticElement` | `bool` | Marks a control as never changing. Reserved; nothing reads it yet |
| `IsFocusable` | `bool` | Whether this control can take the keyboard focus of its dialog - by being clicked or by being tabbed to |
| `HasKeyboardFocus` | `bool` | Whether this control currently holds the keyboard focus of its dialog |
| `MaxSize` | `PointD` | An upper limit for the measured size, in unscaled author units |
| `ScaledMaxSize` | `PointD` | The size cap in device pixels. Zero on an axis still means no limit |
| `ClipsChildren` | `bool` | Cut everything this control's descendants draw at its content box, and stop the layout from shrinking them to fit |
| `WantsAllKeyboardInput` | `virtual bool` | Whether this control wants every key while it is focused, instead of only the ones the dialog acts on itself |
| `MeasuredContentSize` | `PointD` | What this control's children add up to, in device pixels, as of the last measure pass - their sizes plus their margins, merged along `InsideOrientation` |
| `CalculatedSize` | `PointD` | What the measure pass came out with, in device pixels |

### Methods

| method | returns | meaning |
|---|---|---|
| `InvokeEventClicked(vsArgs)` | `void` | Raises `Clicked`. Called by the dialog, and by the harness |
| `InvokeEventMouseMove(vsArgs)` | `void` | Raises `MouseMove` |
| `InvokeEventEnter(vsArgs)` | `void` | Raises `Enter` |
| `InvokeEventExit(vsArgs)` | `void` | Raises `Exit` |
| `InvokeEventMouseDown(vsArgs)` | `void` | Raises `MouseDown` |
| `InvokeEventMouseUp(vsArgs)` | `void` | Raises `MouseUp` |
| `InvokeEventMouseWheel(vsArgs)` | `void` | Raises `MouseWheel` from the game's own wheel event |
| `InvokeEventMouseWheel(args)` | `void` | Raises it from arguments that already exist, so a control can see that something below it has used the tick already |
| `InvokeEventKeyDown(args)` | `void` | Unlike the mouse invokers this takes the finished arguments rather than the game's event: the same instance travels to every subscriber so that setting `Handled` anywhere is seen by the dialog afterwards |
| `InvokeEventKeyUp(args)` | `void` | Raises `KeyUp` |
| `InvokeEventKeyPress(args)` | `void` | Raises `KeyPress` |
| `InvokeGotFocus()` | `void` | Raises the focus events |
| `InvokeLostFocus()` | `void` | Raises `LostFocus`. The dialog owns the focus, so it is the caller |
| `PerformClick()` | `void` | Raises `Clicked` without a mouse, which is what Enter and Space on the focused control do |
| `SetLayoutSize(size)` | `void` | Size assignment for the layout passes. Unlike the `Size` setter this leaves `ExplicitSize` alone, so stretching and clipping stay repeatable |
| `ClampToMaxSize(measured)` | `PointD` | Applies `MaxSize` to a measured size. A control that overrides `CalculateSize` has to run its result through this, otherwise the cap is silently ignored for that control |
| `new UIControl(_Name, _Size, _Orientation, _Margin, _Padding, _Index)` | constructor | Every control takes the same layout arguments; a `null` size means auto-sizing |
| `GenerateRenderData(surface, context)` | `virtual void` | Draws this control and all of its children onto the shared Cairo surface of the dialog |
| `ContentBox()` | `virtual LayoutRect` | The area this control's children were laid out into: its own box inset by its padding |
| `OnDialogShown()` | `virtual void` | The dialog this control is in was just shown |
| `OnDialogHidden()` | `virtual void` | The counterpart. Same rule about calling the base |
| `GenerateInteractiveRenderData(api, deltaTime)` | `virtual void` | The second drawing pass, run every frame after the Cairo surface has been put on screen |
| `ArrangeBox()` | `virtual LayoutRect` | The area the arrange pass stretches children across |
| `PaddingBox()` | `LayoutRect` | The control's own box inset by its padding, with nothing else taken off |
| `EffectiveClip()` | `LayoutRect?` | The region this control is actually allowed to paint in, or null when nothing clips it - the overlap of the content boxes of every clipping ancestor, plus its own when it clips |
| `PerformLayout()` | `virtual void` | Runs a full layout pass over this control and everything below it: measure, then arrange (stretch, position, clip) |
| `GetScreenPosition()` | `PointD` | Where this control sits on screen, in device pixels |
| `CalculateChildrenRelationship()` | `void` | Walks the tree and wires `Parent` and `Dialog` on every control below this one |
| `RecomposeToMain()` | `void` | Re-runs layout and redraws the dialog |
| `CalculateSize()` | `virtual PointD` | Calculates the size of this control based on its children and settings. Does NOT apply clipping - that happens in position calculation |
| `NormalizeChildrenByDelta()` | `virtual void` | Normalizes children sizes based on delta division of parent's available space |
| `CalculateAllPositions()` | `virtual void` | Calculates positions for this control and all its children |
| `CalculatePosition(previousSibling)` | `void` | Places this control relative to its parent and the sibling before it, along the parent's `InsideOrientation` |
| `HitTest(screenX, screenY)` | `UIControl?` | Performs hit testing to find which control is at the given screen coordinates. Returns null if the click is outside the dialog or no control is found |
| `ContainsLocalPoint(localX, localY)` | `bool` | Checks whether a point given in dialog local coordinates lies inside this control |
| `HitTestRecursive(control, localX, localY)` | `virtual UIControl?` | Recursively searches the control hierarchy for the deepest control at the given dialog local position |
| `FocusableControls(root)` | `static IEnumerable<UIControl>` | Every focusable control below `root`, in tab order |
| `NextFocusable(root, current, backwards)` | `static UIControl?` | The control Tab moves to, or Shift+Tab when `backwards` is set |
| `OnPropertyChanged(propertyName)` | `void` | Raises `PropertyChanged`. Call it from a custom property setter |

### Events

| event | argument | meaning |
|---|---|---|
| `PropertyChanged` | `PropertyChangedEventArgs` | A property on this control was written through `SetProperty` |
| `Clicked` | `MouseEventArgs` | A full click on this control. Enter and Space raise it too, via `PerformClick` |
| `Enter` | `MouseEventArgs` | The cursor moved onto the control |
| `Exit` | `MouseEventArgs` | The cursor left it again |
| `MouseDown` | `MouseEventArgs` | A button went down on it |
| `MouseUp` | `MouseEventArgs` | A button came up on it |
| `MouseMove` | `MouseEventArgs` | The cursor moved while over it |
| `MouseWheel` | `MouseWheelEventArgs` | A wheel tick, offered to the control under the cursor and then to its parents |
| `KeyDown` | `KeyEventArgs` | A key went down while this control had the focus. Raw key codes |
| `KeyUp` | `KeyEventArgs` | That key came up again |
| `KeyPress` | `KeyEventArgs` | A typed character, with the keyboard layout applied - umlauts, accents, dead keys |
| `GotFocus` | `EventArgs` | Raised when this control became the keyboard focus of its dialog |
| `LostFocus` | `EventArgs` | Raised when it lost that focus again |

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

Switching a bar on switches clipping on, because scrolling without it just draws the content over
whatever surrounds the container. Switching the last bar off again does **not** switch clipping off:
it may have been wanted on its own.

The children live in the viewport rather than the whole padding box, so the strip a bar occupies is
not theirs to be stretched into. The container still measures its content in full - that measurement
is what tells it whether there is anything to scroll - so a scrolling container needs a size of its
own: an auto-sizing one grows to fit its content and there is nothing left to scroll.

### RectangleControl

#### Properties

| property | type | meaning |
|---|---|---|
| `BorderWidth` | `int` | Stroke width in author units. 0 draws no border |
| `RoundedCorners` | `int` | Corner radius in author units. 0 draws square corners |
| `BorderColor` | `ElementColor` | The stroke colour |
| `BackgroundColor` | `ElementColor` | The fill colour. Transparent by default |
| `Pattern` | `SurfacePattern?` | A Cairo pattern painted instead of the flat fill |
| `HiddenBorders` | `RectangleBorderStyle[]` | Sides to leave unstroked, as `RectangleBorderStyle` values |
| `BlurRange` | `double` | Gaussian blur radius over the border area. This is how the embossed look is made |
| `BlurEdgeWidth` | `int` | How wide a band around the border the blur covers |
| `EnableVerticalScrollbar` | `bool` | Grows a vanilla styled bar on the right. Switches `ClipsChildren` on with it |
| `EnableHorizontalScrollbar` | `bool` | The same along the bottom |
| `ScrollOffset` | `PointD` | How far the content is currently moved, in device pixels |
| `ContentSize` | `PointD` | What the children measured to, in full |
| `ViewportSize` | `PointD` | How much of that is on screen, bars taken off |
| `MaxScrollOffset` | `PointD` | How far it may be moved. Zero on an axis means there is nothing to scroll |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new RectangleControl(borderWidth, roundedCorners, borderColor, backgroundColor, pattern, hiddenBorders, blurRange, blurEdgeWidth, _Name, _Size, _Orientation, _Margin, _Padding, _Index)` | constructor | Everything about the box up front, then the usual layout arguments |
| `new RectangleControl()` | constructor | A plain transparent box, to be filled in afterwards |
| `CalculateSize()` | `override PointD` | Measure pass: works out how much room the control needs and stores it in `CalculatedSize` |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the control onto the dialog surface |
| `ContentBox()` | `override LayoutRect` | Children live in the viewport, not in the whole padding box: the strip a bar occupies is not theirs to be stretched into or drawn in |
| `ArrangeBox()` | `override LayoutRect` | On a scrolling axis the children get the whole content to spread over, not just the visible strip - a row in a horizontally scrolling list has to be able to be wider than the window it is scrolled through |
| `ScrollTo(offsetX, offsetY)` | `bool` | Moves the content to an absolute offset. False when nothing moved |
| `ScrollBy(deltaX, deltaY)` | `bool` | Moves it by a delta, clamped. False when it was already at the end |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |
| `ApplyScrollOffsetToChildren()` | `void` | Shifts the laid out children by the current scroll offset, after clamping it |

### ElementColor

#### Properties

| property | type | meaning |
|---|---|---|
| `R` | `byte` | Red, 0..255 |
| `G` | `byte` | Green, 0..255 |
| `B` | `byte` | Blue, 0..255 |
| `A` | `byte` | Alpha, 0..255 |
| `RNormalized` | `double` | Red as 0..1, which is what Cairo wants |
| `GNormalized` | `double` | Green as 0..1 |
| `BNormalized` | `double` | Blue as 0..1 |
| `ANormalized` | `double` | Alpha as 0..1 |
| `Transparent` | `static ElementColor` | Fully transparent black |
| `White` | `static ElementColor` | Opaque white |
| `Black` | `static ElementColor` | Opaque black |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ElementColor(byte r, byte g, byte b, byte a)` | constructor | From bytes, 0..255 per channel |
| `new ElementColor(double r, double g, double b, double a)` | constructor | From 0..1 doubles, which is what Cairo and `GuiStyle` use |
| `new ElementColor(double[] colors)` | constructor | From a `double[4]`, e.g. `GuiStyle.DialogStrongBgColor` |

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

### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The text. The label measures itself from it |
| `FontName` | `string` | A font the game has, e.g. `GuiStyle.StandardFontName` |
| `FontSize` | `int` | In author units, so it scales with the GUI scale |
| `FontWeight` | `FontWeight` | Cairo's `Normal` or `Bold` |
| `FontSlant` | `FontSlant` | Cairo's `Normal`, `Italic` or `Oblique` |
| `TextColor` | `ElementColor` | The colour the glyphs are drawn in |
| `Orientation` | `TextOrientation` | A `TextOrientation`, hiding the inherited `Orientation` on purpose |
| `WordWrap` | `bool` | Wrap into several lines instead of measuring one long one |
| `LineHeight` | `int` | Distance between wrapped lines, in author units |

### Methods

| method | returns | meaning |
|---|---|---|
| `new TextLabelControl(text, fontName, fontSize, fontWeight, fontSlant, textColor, orientation, wordWrap, lineHeight, padding, _Name, _Size, _Orientation, _Margin, _Padding, _Index)` | constructor | Text, font and orientation up front, then the usual layout arguments |
| `new TextLabelControl()` | constructor | An empty label, to be filled in afterwards |
| `CalculateSize()` | `override PointD` | Measure pass: works out how much room the control needs and stores it in `CalculatedSize` |
| `MeasureNaturalSize()` | `PointD` | The size the text itself needs, whatever the box was stretched to |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the control onto the dialog surface |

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

Icon and caption are centred **together**, not each in its own half: the pair is measured, the pair
is placed, so a button with an icon still looks centred. Which is worth spelling out, because it is
where this went wrong twice. `base.CalculateAllPositions()` ends in `NormalizeChildrenByDelta()`,
which overwrites a child's **size** but not its position - so a caption given a narrower box to
centre itself in gets its full width back afterwards and ends up drawn off to one side. The caption
keeps the full width and only its `Position` is shifted, which survives that pass.

`ShowEmboss = false` is what a dense panel wants. The vanilla emboss is a light stroke around every
button, and a dozen of them in a small space is a grid of white lines - the first thing a mod
developer looking at a packed dialog asked to be able to turn off.

### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The caption. The button sizes itself to it unless given a fixed size |
| `IconName` | `string?` | One of the game's GUI icons drawn on the button - a wrench, a trash can, an arrow |
| `IconAsset` | `AssetLocation?` | A picture from the mod's assets instead of a named icon |
| `UnscaledIconSize` | `double` | How big the icon is drawn, in author units |
| `IconHeightFraction` | `double` | How much of the button's height an automatically sized icon takes |
| `UnscaledIconInset` | `double` | How far the icon sits from the left edge when there is a caption too |
| `ShowEmboss` | `bool` | The bevel: a light edge along the top left and a dark one along the bottom right |

### Methods

| method | returns | meaning |
|---|---|---|
| `new ButtonControl(_Name, _Size, _Orientation, _Margin, _Padding, _Index)` | constructor | A `PointD(0, 0)` size means auto-sizing, not a zero sized button |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | A button is an atomic hit target: its border and label children must never become the hovered/pressed control, otherwise the visual state handlers below never fire |
| `CalculateSize()` | `override PointD` | Measures caption and icon together, then adds the frame |
| `NormalizeChildrenByDelta()` | `override void` | Passes the button size on to frame, emboss and caption |
| `CalculateAllPositions()` | `override void` | Places the parts through the one `LayoutParts()` all three passes share |
| `GenerateRenderData(surface, ctx)` | `override void` | The button and its parts, and then the icon on top of them |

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

### ContextMenuControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Owner` | `UIControl` | The control this menu belongs to. The popup is placed relative to it |
| `Anchor` | `ContextMenuAnchor` | Which corner of `Owner` the popup is placed at |
| `Offset` | `PointD` | Shifted from the anchor corner, in device pixels |
| `Items` | `IReadOnlyList<ContextMenuItem>` | The entries, in the order they are drawn |
| `IsOpen` | `bool` | Whether the popup is showing |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ContextMenuControl(owner, items, contextMenuTitle, contextMenuAnchor)` | constructor | The control the menu hangs on. The menu adds itself to its children, so the layout gives the anchor a position |
| `CreateMenuBackground(name)` | `static RectangleControl` | The box a menu is drawn on, matching GuiElementListMenu: a solid GuiStyle.DialogStrongBgColor fill with a 2px stroke in black at half alpha |
| `Show()` | `void` | Opens the popup at the anchor. Builds it on first use |
| `Hide()` | `void` | Closes this menu. Sub menus below it close with it |
| `Toggle()` | `void` | What a button click usually wires to |
| `HideChain()` | `void` | Closes this menu and every menu it was opened from. Picking an entry in a sub menu dismisses the whole cascade, not just the level it sits in |
| `CalculateSize()` | `override PointD` | The anchor takes no space in the host tree |
| `GenerateRenderData(surface, context)` | `override void` | The anchor draws nothing - the popup has its own surface |
| `Dispose()` | `void` | Disposes the popup dialog and every sub menu below it |

#### Events

| event | argument | meaning |
|---|---|---|
| `ItemActivated` | `ContextMenuItemEventArgs` | Raised when an entry of this menu is picked - and also when one of a menu nested below it is, because the event bubbles up the cascade |

### ContextMenuItem

#### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The caption of the entry |
| `OwnerMenu` | `ContextMenuControl?` | The menu this entry belongs to. Named OwnerMenu on purpose - Parent is the layout parent on UIControl and must not be shadowed, the layout engine relies on it |
| `ChildItems` | `IReadOnlyList<ContextMenuItem>` | The entries of the sub menu. Empty for a plain command |
| `SubMenu` | `ContextMenuControl?` | The nested menu, present only when this entry has child items |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ContextMenuItem(text, childItems)` | constructor | An entry, or with child items a sub menu opener |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | An entry is an atomic hit target |
| `CalculateSize()` | `override PointD` | Width comes from the text, height is the fixed vanilla row height. Both children are then stretched over the whole row so the highlight covers it and the label centres in it |
| `NormalizeChildrenByDelta()` | `override void` | Arrange pass: hands the children the size they ended up sharing |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |

#### Events

| event | argument | meaning |
|---|---|---|
| `Activated` | `EventArgs` | Raised when an entry without child items is clicked |

### ContextMenuItemEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `Item` | `ContextMenuItem` | The entry that was picked |
| `Path` | `IReadOnlyList<ContextMenuItem>` | The entry and every entry it is nested under, outermost first. For a top level entry this holds just that entry; picking "Text 2" under "More" gives ["More", "Text 2"] |
| `Text` | `string` | Shorthand for the caption of `Item` |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ContextMenuItemEventArgs(item, path)` | constructor | Raised by the menu, not built by callers |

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

Clicks are dispatched by region: the cross closes, the burger opens the menu, the rest of the bar is
drag surface. Dragging keeps a strip of the dialog on screen so it cannot be pulled out of reach.

Drawn to match `GuiElementDialogTitleBar` step for step, including its quirks: the light inset
stroke is in raw pixels while everything around it scales, and the soft edge comes from blurring the
surface after the stroke rather than from a gradient. The two icons are drawn by the game's own
`IconUtil`, so they are the same shapes vanilla uses rather than a lookalike.

### Properties

| property | type | meaning |
|---|---|---|
| `Title` | `string` | The caption drawn in the bar |
| `IsMovable` | `bool` | Whether the dialog can be dragged by this bar. Switching it on also turns off the automatic centering of the dialog, because a dragged dialog must keep where it was put |
| `Menu` | `ContextMenuControl?` | The Fixed / Movable menu behind the burger icon |

### Methods

| method | returns | meaning |
|---|---|---|
| `new TitleBarControl(title)` | constructor | The caption. The bar spans the full width of its parent |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | A bar is one piece - clicks are dispatched by region, not by child control |
| `CalculateSize()` | `override PointD` | The parent's width and vanilla's title bar height |
| `GenerateRenderData(surface, ctx)` | `override void` | The bar, its inset stroke, the caption and the two icons |

### Events

| event | argument | meaning |
|---|---|---|
| `CloseRequested` | `EventArgs` | Raised when the close cross is clicked. Closes the dialog if unhandled |

---

## CheckboxControl

A box the player switches on and off, with an optional caption beside it.

```csharp
var box = new CheckboxControl("Show advanced options", isChecked: true);
box.CheckedChanged += (s, isChecked) => settings.ShowAdvanced = isChecked;
```

Drawn the way `GuiElementSwitch` draws itself: a sunken square, and when it is on an inner square
filled with the water pattern the game uses for exactly this. The whole control is the hit target,
caption included - a checkbox whose label does not toggle it is a small daily annoyance.

### Properties

| property | type | meaning |
|---|---|---|
| `UnscaledBoxSize` | `const double` | GuiElementSwitch's default size and padding |
| `IsChecked` | `bool` | Whether the box is ticked. Setting it raises `CheckedChanged`, so a handler sees a change made from code the same way it sees one made by the player |
| `Text` | `string` | The caption beside the box. Empty for a box on its own |

### Methods

| method | returns | meaning |
|---|---|---|
| `new CheckboxControl(text, isChecked, _Name, _Margin)` | constructor | Caption and initial state. An empty caption leaves a bare box |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | The control is one hit target: the caption toggles the box, and the label must not take the click on its way there |
| `CalculateSize()` | `override PointD` | The box plus, when there is a caption, its width and the gap |
| `NormalizeChildrenByDelta()` | `override void` | Hands the caption the room left beside the box |
| `CalculateAllPositions()` | `override void` | Puts the caption beside the box, vertically centred |
| `GenerateRenderData(surface, ctx)` | `override void` | The sunken square, and the water pattern over it when ticked |

### Events

| event | argument | meaning |
|---|---|---|
| `CheckedChanged` | `bool` | Raised whenever the tick changes, by click, by keyboard or from code |

---

## TextInputControl

A single line field: a search box, a name, a number.

```csharp
var search = new TextInputControl(_Name: "search");
search.PlaceholderText = "Search items...";
search.TextChanged  += (s, text) => Filter(text);
search.EnterPressed += (s, text) => Submit(text);
```

Characters arrive through `UIControl.KeyPress`, which exists only because of
`ClientMainKeyPressPatch` - the game does not offer typed characters to anything that is not one of
its own dialogs. `KeyDown` is not a substitute: it carries a raw key code, so it cannot tell an "a"
from an "A" and cannot produce an umlaut at all. See
[Input, Focus and Rendering](Input-Focus-and-Rendering) for the patch.

The field asks for every key while it is focused (`WantsAllKeyboardInput`), so typing an E does not
open the inventory in the middle of a word. Escape still leaves.

Not there yet: selecting a range, cut and paste, and a blinking caret. The caret is solid on
purpose - blinking means redrawing the dialog surface twice a second for a two pixel bar.

### Properties

| property | type | meaning |
|---|---|---|
| `UnscaledDefaultHeight` | `const double` | Vanilla's text field height, used when none is assigned |
| `Text` | `string` | What is in the field. Setting it puts the caret at the end and raises `TextChanged`, so a handler sees a change from code like one from typing |
| `PlaceholderText` | `string` | Shown in place of the text while the field is empty |
| `MaxLength` | `int` | How many characters fit. 0 - the default - means no limit |
| `IsPassword` | `bool` | Show dots instead of the text |
| `CharacterFilter` | `Func<char, bool>?` | Called for every character before it is taken. Return false to refuse it - a number field lets digits through and nothing else |
| `WantsAllKeyboardInput` | `override bool` | While focused this field takes every key, so typing does not trigger the game's hotkeys. The dialog keeps Escape out of that, so there is always a way out |

### Methods

| method | returns | meaning |
|---|---|---|
| `new TextInputControl(_Name, _Size, _Margin)` | constructor | A field with no text. Give it a size or let it take vanilla's height |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | One hit target: the label must not take the click meant for the field |
| `CalculateSize()` | `override PointD` | The assigned width and the default height, unless both are given |
| `NormalizeChildrenByDelta()` | `override void` | The field has no children to stretch; the caret follows the box |
| `CalculateAllPositions()` | `override void` | Places the box and works out where the caret sits in it |
| `GenerateRenderData(surface, ctx)` | `override void` | The sunken box, the text or the placeholder, and the caret |

### Events

| event | argument | meaning |
|---|---|---|
| `TextChanged` | `string` | Raised whenever the text changes, by typing or from code |
| `EnterPressed` | `string` | Raised when Enter is pressed in the field. The text is the argument |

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

Drawn like `GuiElementStatbar` - a dark trough with a raised bevel and a filled bar over the part
that is done - because that is the bar players already read as "how far along is this".

Nothing here polls. Set `Value` from a tick listener or from the change events of whatever it is
measuring: a control that reads the world every frame keeps redrawing a dialog nobody is looking at.

### Properties

| property | type | meaning |
|---|---|---|
| `UnscaledDefaultHeight` | `const double` | Vanilla's default statbar height |
| `Value` | `double` | Where the bar stands. Clamped into `Min`..`Max` |
| `Min` | `double` | The low end of the range. `Value` is clamped into it |
| `Max` | `double` | The high end. Setting it below `Min` is corrected, not thrown at |
| `Fraction` | `double` | How full it is, 0 to 1. What the drawing actually uses |
| `BarColor` | `ElementColor` | The colour of the filled part |
| `RightToLeft` | `bool` | Fill from the right instead of the left |
| `Text` | `string` | Text drawn over the bar - a percentage, a count, a name. Empty for a plain bar |

### Methods

| method | returns | meaning |
|---|---|---|
| `new ProgressBarControl(_Name, _Margin)` | constructor | A bar at 0..100 with no caption |
| `CalculateSize()` | `override PointD` | The assigned width and vanilla's statbar height |
| `NormalizeChildrenByDelta()` | `override void` | Hands the caption the width of the bar |
| `CalculateAllPositions()` | `override void` | Centres the caption over the trough |
| `GenerateRenderData(surface, ctx)` | `override void` | The trough, the filled part and the caption over it |

### Events

| event | argument | meaning |
|---|---|---|
| `ValueChanged` | `double` | Raised when the value changes, whoever changed it |

---

## TabsControl

A row of tabs with one page showing at a time.

```csharp
var tabs = new TabsControl();
tabs.AddTab("Input", inputPanel);
tabs.AddTab("Output", outputPanel);
tabs.SelectionChanged += (s, e) => capi.ShowChatMessage("Now on " + e.Page.Caption);
```

The pages belong to the control, which is the part that makes it worth having: adding a tab and
adding what is on it is one call, and showing and hiding them is then nobody's job. A caller who
wants the pages arranged somewhere else can still have that - pass null content and listen on
`SelectionChanged`.

### TabsControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Tabs` | `IReadOnlyList<TabPage>` | The tabs, in order |
| `SelectedIndex` | `int` | Which tab is showing, or -1 when there are none |
| `SelectedTab` | `TabPage?` | The page that is showing, or null while there are no tabs |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new TabsControl(_Name, _Margin)` | constructor | An empty tab strip. Fill it with `AddTab` |
| `AddTab(caption, content)` | `TabPage` | Adds a tab |
| `Select(index)` | `void` | Selects a tab from code, exactly as a click on its header would |

#### Events

| event | argument | meaning |
|---|---|---|
| `SelectionChanged` | `TabSelectedEventArgs` | Raised when the showing tab changes, by click, by keyboard or from code |

### TabPage

#### Properties

| property | type | meaning |
|---|---|---|
| `Caption` | `string` | What the tab header reads |
| `Content` | `UIControl?` | What the tab shows. Null for a tab the caller arranges itself |

### TabSelectedEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `Page` | `TabPage` | The page that was selected |
| `Index` | `int` | Its place in `Tabs` |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new TabSelectedEventArgs(page, index)` | constructor | Raised by the control, not built by callers |

---

## ImageControl

An SVG icon or a texture from any mod's assets, scaled into the space it is given.

```csharp
var logo = new ImageControl(new AssetLocation("mymod:textures/gui/logo.svg"));
logo.Size = new PointD(64, 64);
logo.IsAutoSize = false;

var gear = new ImageControl(_Name: "gear") { IconName = GuiIcons.MenuIcon };
```

A broken or missing icon draws nothing and is remembered as broken rather than being retried every
frame. This is not caution for its own sake: `IconUtil.DrawIconInt` runs whatever renderer another
mod registered under that name, and one of the game's own - the waypoint map layer's - throws when
it is asked to draw outside the map. An icon gallery that walks every registered name would take the
client down with it.

### Properties

| property | type | meaning |
|---|---|---|
| `Asset` | `AssetLocation?` | The picture to show. Null to show nothing, or to use `IconName` |
| `IconName` | `string?` | One of the game's own GUI icons, drawn in `IconColor` |
| `IconColor` | `ElementColor` | The colour a named icon is drawn in. Ignored for an asset |
| `Fit` | `ImageFit` | How the picture is fitted into the control's box |
| `Opacity` | `double` | Drawn over the picture, 0 to 1. For a disabled look, or a fade |

### Methods

| method | returns | meaning |
|---|---|---|
| `new ImageControl(asset, _Name, _Size, _Margin)` | constructor | An asset to draw, or none and an `IconName` instead |
| `CalculateSize()` | `override PointD` | The assigned size. A picture has no natural size in author units |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the asset or the icon, scaled by `Fit` and faded by `Opacity` |

---

## ColorPickerControl

A square for saturation and brightness, a strip of hues beside it, and a swatch showing what came
out.

```csharp
var picker = new ColorPickerControl(_Name: "tint");
picker.SelectedColor = new ElementColor(0.2, 0.6, 1.0, 1.0);
picker.ColorChanged += (s, color) => preview.BackgroundColor = color;
```

Pressing inside either part captures the mouse, so a drag keeps working when the cursor leaves the
control - letting go of a colour halfway through because the pointer slipped over the edge is what
makes a picker feel broken.

Mouse coordinates in the event arguments are **screen** coordinates while `Position` and `Size` are
dialog local, and a hit test that forgets to convert simply never matches. Worth repeating here
because it is the bug this control shipped with: the picker drew correctly and ignored every click.

### Properties

| property | type | meaning |
|---|---|---|
| `SelectedColor` | `ElementColor` | The picked colour. Setting it moves the marks to match |
| `Hue` | `double` | Hue, saturation and brightness of the pick, each 0 to 1 |
| `Saturation` | `double` | The horizontal axis of the square, 0..1 |
| `Brightness` | `double` | The vertical axis of the square, 0..1 |

### Methods

| method | returns | meaning |
|---|---|---|
| `new ColorPickerControl(_Name, _Size, _Margin)` | constructor | A picker at full red. Give it a size or take the default square |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | One hit target - the picker has no children to lose a click to anyway |
| `CalculateSize()` | `override PointD` | The square, the hue strip beside it and the gap between them |
| `GenerateRenderData(surface, ctx)` | `override void` | The saturation square, the hue strip, both marks and the swatch |
| `FromHsv(hue, saturation, value)` | `static ElementColor` | Hue, saturation and brightness to a colour. All three are 0 to 1 |
| `ToHsv(color)` | `static (double Hue, double Saturation, double Value)` | And back again |

### Events

| event | argument | meaning |
|---|---|---|
| `ColorChanged` | `ElementColor` | Raised whenever the pick changes, by dragging or from code |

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

### DropdownControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Items` | `IReadOnlyList<DropdownItem>` | The entries, in list order. Replace them with `SetItems` |
| `SelectedIndex` | `int` | The selected entry's position, or -1 for none. Setting it raises `SelectionChanged` exactly as a click on the entry would |
| `SelectedItem` | `DropdownItem?` | The entry that is picked, or null |
| `SelectedValue` | `object?` | The payload the caller attached to the selected entry |
| `SelectedStack` | `ItemStack?` | The stack of the selected entry, for a dropdown built from item stacks |
| `PlaceholderText` | `string` | Shown in the closed box while nothing is selected |
| `MaxVisibleItems` | `int` | How many entries are shown before the list starts scrolling |
| `MaxListHeight` | `double` | The same limit in author units, for a caller who thinks in height rather than in entries. Zero, the default, means no limit. Whichever of the two is stricter wins |
| `RowStyle` | `DropdownRowStyle` | How the rows are laid out. `Auto` - the default - gives a list built from item stacks the handbook look and everything else the menu look |
| `RowStriping` | `bool` | Shade every other row a touch differently, so a wide row's caption and its icon can still be read as belonging together. On by default. Worth turning off only for a list of two or three rows, where the banding is a pattern without a job |
| `IsOpen` | `bool` | Whether the list is showing |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new DropdownControl(_Name, _Size, _Margin)` | constructor | An empty dropdown. Feed it with `SetItems` |
| `SetItems(items)` | `void` | Replaces the entries |
| `CreateListBox(name, items, selectedIndex, style)` | `static RectangleControl` | The list box a dropdown puts into its popup, filled the way the popup gets it |
| `FillListBox(box, items, selectedIndex, style)` | `static void` | Puts the entries into a list box that already exists, giving them all the metrics of the chosen style |
| `Select(index)` | `void` | Selects by position; -1 clears the selection |
| `SelectByValue(value)` | `bool` | Selects the first entry whose `Value` matches |
| `Open()` | `void` | Opens the list under the box, or above it when there is no room below |
| `Close()` | `void` | Closes it again |
| `Toggle()` | `void` | What a click on the closed box does |
| `SizeListBox(listBox, itemCount, metrics, measuredItemWidth, maxVisibleItems, maxListHeight, minWidth, availableHeight)` | `static void` | Sizes a list box in author units rather than letting it grow |
| `AvailableScreenHeight(control)` | `static double` | How tall the list may be and still fit on the screen, in author units |
| `MeasureItemWidth(items, metrics)` | `static double` | The width the widest of these entries needs, in author units. Shared with `ItemTypeSelectorControl`, which opens the same kind of list |
| `CalculateSize()` | `override PointD` | Auto sizing takes the widest entry plus the arrow button, so the box does not change width when the player picks something else |
| `NormalizeChildrenByDelta()` | `override void` | Arrange pass: hands the children the size they ended up sharing |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | A dropdown is an atomic hit target: the label inside it must not become the hovered control, or the click never reaches the toggle |
| `GenerateRenderData(surface, ctx)` | `override void` | The closed box, straight out of GuiElementDropDown.ComposeElements: a black fill at 0.2 with an inward bevel, and the arrow button on the right in the dialog background colour with an outward one, tinted with the highlight colour and carrying a triangle |
| `GenerateInteractiveRenderData(api, deltaTime)` | `override void` | The icon of the current selection, which cannot go into a Cairo surface |
| `Dispose()` | `void` | Disposes the popup the list lives in |

#### Events

| event | argument | meaning |
|---|---|---|
| `SelectionChanged` | `DropdownSelectionEventArgs` | Raised when the selection changes, by click, by keyboard or from code |

### DropdownItem

#### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The caption. Taken from the stack when the entry was built from one |
| `Value` | `object?` | Whatever the caller wants to get back out of the selection |
| `Stack` | `ItemStack?` | The stack this entry stands for, if it was built from one |
| `IconName` | `string?` | A vanilla GUI icon name, for entries that are not items |
| `TooltipSlot` | `ItemSlot?` | The slot the game's item tooltip is read from, or null for a text entry |
| `HasIcon` | `bool` | True when this entry brings anything to put in the icon column |
| `IsSelected` | `bool` | Whether this is the entry the dropdown currently shows |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new DropdownItem(text, value, iconName)` | constructor | A plain text entry, optionally with one of the game's GUI icons |
| `new DropdownItem(stack, value, text)` | constructor | An entry that stands for an item stack: the stack is its icon, its name is the caption unless one is given, and hovering it shows the game's item tooltip |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | An entry is an atomic hit target |
| `CalculateSize()` | `override PointD` | Measure pass: works out how much room the control needs and stores it in `CalculatedSize` |
| `NormalizeChildrenByDelta()` | `override void` | Arrange pass: hands the children the size they ended up sharing |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the control onto the dialog surface |
| `GenerateInteractiveRenderData(api, deltaTime)` | `override void` | Draws what cannot go on the surface - item stacks - per frame, above it |

### DropdownSelectionEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `Item` | `DropdownItem?` | The entry, or null when the selection was cleared |
| `Index` | `int` | Its position in the list, or -1 when nothing is selected |
| `Value` | `object?` | Shorthand for the payload the caller attached to the entry |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new DropdownSelectionEventArgs(item, index)` | constructor | Raised by the dropdown, not built by callers |

### DropdownRowMetrics

The measurements one row is drawn to, in author units. A caller picks between them with `RowStyle`
rather than filling one in, but the struct is public because every list here is measured through it
- a [ListViewControl](#listviewcontrol-and-listviewitem), a
[TreeViewControl](#treeviewcontrol-and-treenode) and the dropdown's own list all ask
`ListRowControl.ResolveMetrics` for one and then hand it to their rows.

#### Properties

| property | type | meaning |
|---|---|---|
| `RowHeight` | `double` | How tall a row is |
| `RowSpacing` | `double` | The gap between two rows. Half of it also sits above the first and below the last |
| `IconSize` | `double` | The size an icon is drawn at |
| `IconLeft` | `double` | How far the icon sits from the left edge of the row |
| `TextLeft` | `double` | Where the caption starts on a row that has an icon |
| `TextLeftWithoutIcon` | `double` | And on a row that has none |
| `AlwaysIconColumn` | `bool` | Keep the icon column even on rows that have nothing to put in it. True for an item list, where one iconless entry would otherwise pull its caption left and break the line the other rows form |
| `Menu` | `static readonly DropdownRowMetrics` | `GuiElementListMenu`: 30 high rows, text indented by 5, nothing between them |
| `ItemList` | `static readonly DropdownRowMetrics` | The handbook list: 25 plus 4 above and below, 10 between rows, a 25 wide icon column that is always kept |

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

### ItemTypeSelectorControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Types` | `IReadOnlyList<ItemStack>` | The types on offer, in list order. Replace them with `SetTypes` |
| `SelectedItemType` | `ItemStack?` | The picked type, or null when nothing is picked |
| `SelectedCode` | `AssetLocation?` | The code of the picked type - what a mod usually stores and reloads |
| `SelectedCollectible` | `CollectibleObject?` | The picked collectible, for a caller that wants the block or item itself |
| `SelectedIndex` | `int` | Its position in `Types`, or -1 when nothing is picked |
| `AllowEmpty` | `bool` | Offer an entry that clears the selection. Off by default - a picker that must always hold something is the more common case |
| `EmptyText` | `string` | The caption of that entry |
| `MaxVisibleItems` | `int` | How many types are listed before the list starts scrolling. 0 = unlimited |
| `MaxListHeight` | `double` | The same limit as a height in author units. 0 = unlimited |
| `IsOpen` | `bool` | Whether the type list is showing |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ItemTypeSelectorControl(_Name, _Margin)` | constructor | Zero by default, like `InventoryGridControl` and unlike most controls: the space around a slot is already in `UnscaledInset`, and a margin on top of it would push this square down against a grid placed beside it |
| `SetTypes(types)` | `void` | Sets the types on offer |
| `SetTypes(collectibles)` | `void` | The same from collectibles, which is how a caller usually has them |
| `Select(index)` | `void` | Picks by position; -1 clears the selection |
| `SelectByCode(code)` | `bool` | Picks the type with this code, if it is on offer |
| `Open()` | `void` | Opens the list of types |
| `Close()` | `void` | Closes it again |
| `Toggle()` | `void` | What a click on the slot does |
| `CalculateSize()` | `override PointD` | One slot plus the room its ring needs, whatever else is going on |
| `NormalizeChildrenByDelta()` | `override void` | Arrange pass: hands the children the size they ended up sharing |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |
| `GenerateRenderData(surface, ctx)` | `override void` | The slot draws itself; this adds the caret that says the square opens something. A picker without it looks like an ordinary slot the player will try to drop items into |
| `CollectVariants(capi, baseCode)` | `static List<ItemStack>` | Every variant of a collectible, for a picker that offers one kind of thing in all its flavours - every rock, every plank |
| `Dispose()` | `void` | Disposes the popup the list lives in |

#### Events

| event | argument | meaning |
|---|---|---|
| `SelectionChanged` | `ItemTypeSelectedEventArgs` | Raised when the picked type changes, by click, by keyboard or from code |

### ItemTypeSelectedEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `Stack` | `ItemStack?` | The type, or null when the selection was cleared |
| `Code` | `AssetLocation?` | Its code, the thing a mod usually wants to store |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ItemTypeSelectedEventArgs(stack)` | constructor | Raised by the selector, not built by callers |

---

## ListRowControl

One row of a list: an icon column, a caption, and the three states a row can be in. A dropdown
entry, a [list view](#listviewcontrol-and-listviewitem) row and a
[tree](#treeviewcontrol-and-treenode) node are this same control underneath, so the banding, the
hover, the icon column and the item tooltip are decided once rather than three times - and a list,
a tree and a menu read as one family instead of as three separate attempts at the same thing.

It is abstract. Subclass it when you are writing a list control of your own, and the row you get is
already an atomic hit target, already focusable, already an `IItemTooltipSource` for a row built
from a stack, and already drawn the way every other row here is drawn.

```csharp
public class MyRow : ListRowControl
{
    public MyRow(string text) : base(text) { }

    protected override void OnActivated(MouseEventArgs e)
    {
        // Clicked, or Enter on the focused row. What that means is yours.
    }
}
```

A container does four things to its rows, and each of them is what keeps a list from looking like a
pile of rows: `ResolveMetrics` picks the row style once for the whole list, `ApplyMetrics` hands it
to every row so a list cannot end up with two row heights, `AlignIconColumns` gives every row the
icon column as soon as one row has an icon - otherwise the captions step in and out down the list -
and `NumberRows` tells each row where it sits, which is what the alternating shade is worked out
from.

Only `OnActivated` has to be overridden. `TextLeft`, `IconLeft`, `ExtraWidth`, `PlaceParts` and
`DrawRowContent` are the hooks a row with more than a caption uses: `ListViewItem` overrides
`ExtraWidth` and `PlaceParts` for its second column, `TreeNodeRowControl` overrides `TextLeft` for
its indent - and because `IconLeft` follows `TextLeft`, that one override moves the text and the
icon together.

`ListRowStyle` is the static class doing the actual painting - `DrawRow`, `DrawBanding`,
`DrawStateFill`, `DrawSeparator`, `DrawAccent`, and the `ListRowState` flags behind them. It holds
no client API at all, which is what lets the layout harness render the real thing.

### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The caption |
| `Stack` | `ItemStack?` | The stack this row stands for, if it was built from one. Read-only |
| `IconName` | `string?` | A vanilla GUI icon name, for rows that are not items. Read-only |
| `TooltipSlot` | `ItemSlot?` | The slot the game's item tooltip is drawn from, for a row built from a stack |
| `HasIcon` | `bool` | True when this row brings anything to put in the icon column |
| `IsSelected` | `bool` | Whether this row is the picked one of its list. Set it with `SetSelected` |
| `RowIndex` | `int` | Where this row sits in its list, which is what decides the alternating shade. Set by the container |
| `ZebraStriping` | `bool` | Alternate the background shade with `RowIndex`. On by default |
| `ShowSeparator` | `bool` | Draw the hairline that separates this row from the next. On by default |
| `RowFontSize` | `protected const int` | `GuiStyle.SmallFontSize`, what list rows are written in |
| `Label` | `protected TextLabelControl` | The caption control. Owned here, placed by `PlaceParts` |
| `RowState` | `protected ListRowState` | What the row currently looks like, for `ListRowStyle` |
| `TextLeft` | `protected virtual double` | Where the caption starts, in author units. A tree node adds its indent here |
| `IconLeft` | `protected virtual double` | Where the icon column starts, in author units. Follows `TextLeft`, so an indented row moves its icon along with its caption |
| `RightInset` | `protected double` | The air the metrics leave at the right hand end of a row, in author units |
| `ExtraWidth` | `protected virtual double` | What a subclass's own parts need next to the caption, in device pixels. Counted into the measured width |
| `FollowsCursorWithFocus` | `protected virtual bool` | Whether the cursor arriving on this row also moves the keyboard focus to it. True for a list that is open because the player is picking from it |

### Methods

| method | returns | meaning |
|---|---|---|
| `new ListRowControl(text, iconName, stack)` | `protected` constructor | A row from a caption, optionally with an icon or a stack in its icon column |
| `SetSelected(selected)` | `void` | Marks this row as the picked one of its list, or unmarks it |
| `TakeFocus()` | `void` | Gives this row the keyboard focus of its dialog |
| `OnActivated(e)` | `protected abstract void` | The row was clicked, or Enter was pressed on it. What that means is the subclass's business |
| `PlaceParts()` | `protected virtual void` | Puts the parts where the metrics say they go. Overridden by a row that has more than a caption |
| `DrawRowContent(surface, ctx)` | `protected virtual void` | Anything a subclass draws between the band and the caption - a tree's expander. Empty here rather than abstract, because most rows have nothing to add |
| `RowBand()` | `protected LayoutRect` | The strip this row owns, gaps included - what `ListRowStyle` paints. It bleeds into the gap on purpose, so a stack drawn larger than its nominal size still sits inside its own highlight |
| `ToLocal(e)` | `protected PointD` | Turns an event's screen coordinates into coordinates inside this row |
| `ResolveMetrics(style, items)` | `static DropdownRowMetrics` | Which metrics a list is drawn with. `Auto` gives a list that has an item stack anywhere in it the handbook's roomy rows, and everything else the tight menu ones |
| `AlignIconColumns(rows, metrics)` | `static void` | One row with an icon gives every row the icon column, so the captions line up instead of stepping in and out down the list |
| `NumberRows(rows, striped)` | `static void` | Tells every row where it sits, and whether the alternating shade is wanted at all |
| `ApplyMetrics(rows, metrics)` | `static void` | Hands the metrics to every row, so a list cannot end up with two row heights |
| `MeasureWidth(items, metrics)` | `static double` | The width the widest of these rows needs, in author units |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | A row is an atomic hit target. Without this the hit test would descend into the caption, and that would take the Enter, Exit and Clicked meant for the row |
| `CalculateSize()` | `override PointD` | Measure pass |
| `NormalizeChildrenByDelta()` | `override void` | Arrange pass: hands the children the size they ended up sharing |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the row and its parts their final position |
| `GenerateRenderData(surface, ctx)` | `override void` | The band, the state fill, the separator and the caption |
| `GenerateInteractiveRenderData(api, deltaTime)` | `override void` | The icon or the item stack, which cannot go into a Cairo surface |

---

## ListViewControl and ListViewItem

A dropdown's list exists only while it is open. A list view stands on the dialog and is the thing
the player works in - it scrolls, it keeps one row picked, and clicking a row folds its details out
**under that row**, the way a DataGrid shows row details.

```csharp
var list = new ListViewControl { Size = new PointD(200, 150), IsAutoSize = false };

list.SetItems(new[] {
    new ListViewItem("Granite", value: "granite") {
        Secondary   = "hard",                           // the right hand column
        Description = "A coarse grained rock.",         // the paragraph in the panel
        Details     = { new DetailEntry("Layer", "Deep") }
    },
    new ListViewItem("Chalk", value: "chalk") { Secondary = "soft" }
});

list.SelectionChanged += (s, e) => capi.ShowChatMessage(e.Value?.ToString());
```

![A list of rocks with a second column, the first row picked and its detail panel folded out under it, pushing the rows below it down](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-list-view.png)

It is a scrolling container first. `IScrollable` is inherited whole from
[RectangleControl](#rectanglecontrol) rather than written again, so the wheel, the vanilla scrollbar
and the clipping at the viewport edge work here exactly as they do in any other container - see
[Clipping and scrolling](#clipping-and-scrolling).

### The detail panel

The panel is an ordinary child of the list sitting between two rows, so it pushes what is below it
down, scrolls with the rows and is clipped at the same edge - nothing floats over anything, and the
details cannot end up somewhere else on the screen than the row they describe.

`DetailView` is the panel itself and exists from the start, whether or not anything is folded out.
`DetailMode` decides where it goes:

| mode | where the details are shown |
|---|---|
| `Inline` | The default. Inside the list, under the picked row |
| `Attached` | In `DetailView`, which you have put somewhere in your own tree - beside the list, under it, on another tab. The list only fills it. For a master-detail screen, where the panel stands still while the list is browsed |
| `None` | Nowhere. `SelectionChanged` and `ItemActivated` still fire |

```csharp
list.ShowDetails(list.Items[0]);   // fold a row out from code
list.CloseDetails();               // and back in
list.AreDetailsOpen;               // whether anything is folded out
```

Clicking another row moves the panel there, and clicking the open row again folds it back in.
`ToggleDetailsOnReclick = false` keeps the DataGrid's own rule instead, where the details only ever
change rows and never close.

The two events are not the same question. `SelectionChanged` reports that the picked row is a
different one; `ItemActivated` reports that a row was clicked or Entered at all, which is also when
the panel is filled - so it fires for a click on the row that was already picked and
`SelectionChanged` does not.

A list that knows more about its rows than their captions overrides `FillDetails` rather than
handling `ItemActivated` - which is exactly what [ItemListViewControl](#itemlistviewcontrol) does.

### ListViewControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Items` | `IReadOnlyList<ListViewItem>` | The rows, in list order. Replace them with `SetItems` |
| `SelectedIndex` | `int` | The picked row's position, or -1 for none. Setting it raises `SelectionChanged` exactly as a click on the row would |
| `SelectedItem` | `ListViewItem?` | The row that is picked, or null |
| `SelectedValue` | `object?` | The payload the caller attached to the picked row |
| `RowStyle` | `DropdownRowStyle` | How the rows are laid out. `Auto` - the default - gives a list built from item stacks the handbook look and everything else the menu look |
| `RowStriping` | `bool` | Shade every other row a touch differently. On by default |
| `DetailView` | `DetailViewControl` | The panel the clicked row is shown in. It exists from the start and is the same object in both modes that use one - what changes is who puts it on screen |
| `DetailMode` | `ListViewDetailMode` | Where the details of the clicked row are shown |
| `AreDetailsOpen` | `bool` | Whether the details are currently folded out. Always false in `None` |
| `ToggleDetailsOnReclick` | `bool` | Whether clicking the row whose details are already open folds them back in. On by default, which is what makes the row a toggle |
| `UnscaledDefaultWidth` | `const double` | What the list is sized to when the caller says nothing, in author units |
| `UnscaledDefaultHeight` | `const double` | The same for its height |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ListViewControl(_Name, _Margin)` | constructor | An empty list at the default size. Fill it with `SetItems` |
| `SetItems(items)` | `void` | Replaces the rows. The selection is kept when the same row is still in the list and cleared otherwise, so refilling a list under a player does not move what they were looking at |
| `AddItem(item)` | `ListViewItem` | Adds one row to the end of the list |
| `AddItem(text, value)` | `ListViewItem` | Adds a plain caption row, the everyday case |
| `Clear()` | `void` | Empties the list and clears the selection |
| `Select(index)` | `void` | Picks by position; -1 clears the selection |
| `SelectByValue(value)` | `bool` | Picks the first row whose `Value` matches |
| `EnsureVisible(index)` | `void` | Scrolls until that row is inside the viewport, and no further - a list that jumped the picked row to the middle would move under the player for no reason |
| `ShowDetails(item)` | `void` | Fills the detail view from a row and folds it out under it. The row is picked first, because that is where the panel goes |
| `CloseDetails()` | `void` | Folds the details back in. The selection stays where it is |
| `FillDetails(view, item)` | `protected virtual void` | Puts a row into the detail view. Override it in a list that knows more about its rows than their captions |
| `CalculateSize()` | `override PointD` | Hands the folded out panel the width it is to lay itself out for, before anything measures it - a wrapping paragraph cannot answer how tall it is until it knows how wide it may be |

#### Events

| event | argument | meaning |
|---|---|---|
| `SelectionChanged` | `ListViewSelectionEventArgs` | Raised when the picked row changes, by click, by keyboard or from code |
| `ItemActivated` | `ListViewSelectionEventArgs` | Raised when a row is clicked or Entered - which is also when the detail view is filled. Fires even when the same row is clicked again, unlike `SelectionChanged` |

### ListViewItem

One row of a list: a caption, optionally a second column, and everything the detail view shows when
it is clicked. The row carries its own details, so a list is filled once rather than filled and then
described again from an event handler.

Derives from [ListRowControl](#listrowcontrol).

#### Properties

| property | type | meaning |
|---|---|---|
| `Value` | `object?` | Whatever the caller wants to get back out of the selection |
| `Secondary` | `string?` | A second column, right aligned and dimmer - a count, a state, a date. Null for a row that is only a caption |
| `Description` | `string?` | The paragraph the detail view shows. Null for a row with nothing to add |
| `Details` | `IList<DetailEntry>` | The labelled facts the detail view shows under the paragraph |
| `DetailContent` | `UIControl?` | A control the detail view shows under the facts - a list of its own, a picture, a row of buttons that act on this row |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ListViewItem(text, value, iconName)` | constructor | A plain caption row, optionally with one of the game's [GUI icons](#guiicons) |
| `new ListViewItem(stack, value, text)` | constructor | A row that stands for an item stack: the stack is its icon, its name is the caption unless one is given, and hovering it shows the game's item tooltip |
| `PlaceParts()` | `protected override void` | The second column takes the right hand end of the row and the caption gets what is left, so the two never overlap however the row is stretched |
| `OnActivated(e)` | `protected override void` | Picks this row and opens its details |

### ListViewSelectionEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `Item` | `ListViewItem?` | The row, or null when the selection was cleared |
| `Index` | `int` | Its position in the list, or -1 when nothing is selected |
| `Value` | `object?` | Shorthand for the payload the caller attached to the row |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ListViewSelectionEventArgs(item, index)` | constructor | Raised by the list, not built by callers |

---

## DetailViewControl

The panel that shows everything about one row of a list: its name, a picture of it, a paragraph of
text and a column of labelled facts. A [ListViewControl](#listviewcontrol-and-listviewitem) owns one
and folds it out under the picked row, but it is an ordinary control - put one anywhere and fill it
yourself.

```csharp
var panel = new DetailViewControl();

panel.Show(
    title: "Granite",
    description: "A coarse grained rock.",
    entries: new[] { new DetailEntry("Layer", "Deep"), new DetailEntry("Hardness", "6") },
    stack: myStack);
```

Everything but the title is optional, and what is left out costs no room: an entry with nothing to
say is taken off the tree rather than left standing as an empty line.

The stack you hand it is cloned. The panel outlives the click that filled it, and a stack still
owned by an inventory can be emptied under it.

`AutoHeight` decides whether the panel takes its height from its content or scrolls inside a fixed
one. Growing and scrolling are alternatives, so switching one on switches the other off.

A panel folded out inside a list wants to grow: the row details have to push the rows below them
down and be scrolled by the list, and a panel with a scrollbar of its own inside a list with a
scrollbar of its own is two bars next to each other, neither of which the player wanted. A panel
standing on its own in a fixed area wants to scroll. The width comes from outside either way.

### DetailViewControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Title` | `string` | The heading. Empty while the panel shows nothing |
| `Description` | `string?` | The paragraph under the picture, or null when there is none |
| `Entries` | `IReadOnlyList<DetailEntry>` | The labelled facts, in the order they are shown |
| `HasContent` | `bool` | True once `Show` has put something in the panel |
| `AutoHeight` | `bool` | Take the height from the content instead of scrolling inside a fixed one |
| `PreviewStack` | `ItemStack?` | The stack the panel is showing a picture of, if any |
| `UnscaledDefaultWidth` | `const double` | What the panel is sized to when the caller says nothing, in author units |
| `UnscaledDefaultHeight` | `const double` | The same for its height |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new DetailViewControl(_Name, _Margin)` | constructor | An empty panel at the default size |
| `Show(title, description, entries, stack, iconName, content)` | `void` | Puts something in the panel. Everything but the title is optional |
| `Show(item)` | `void` | Fills the panel from a `ListViewItem` - what a list does when a row is clicked |
| `Clear()` | `void` | Empties the panel. The frame stays, the content does not |
| `CalculateSize()` | `override PointD` | Hands the wrapped paragraph its width before anything measures it |

#### Events

| event | argument | meaning |
|---|---|---|
| `ContentChanged` | `EventArgs` | Raised whenever the panel is filled with something else, or emptied |

### DetailEntry

One labelled fact in a panel.

| member | type | meaning |
|---|---|---|
| `Label` | `string` | The left hand column |
| `Value` | `string` | The right hand one |
| `new DetailEntry(label, value)` | constructor | Both at once. Immutable afterwards |

### DetailRowControl

One `label: value` line of a panel. It places its two labels itself rather than stacking them, so
the values of a whole column line up: two lines whose labels are different lengths would otherwise
start their values in different places.

| member | type | meaning |
|---|---|---|
| `LabelFraction` | `double` | How much of the line the label column takes. 0.45 by default |
| `new DetailRowControl(entry)` | constructor | The line for one entry |

---

## ItemListViewControl

A [list view](#listviewcontrol-and-listviewitem) of item stacks: the handbook's row style, the
game's item tooltip on every row, and a detail view that describes the picked item with the game's
own words rather than with text you typed a second time.

```csharp
var items = new ItemListViewControl { Size = new PointD(230, 280), IsAutoSize = false };

items.SetStacks(stacks);            // or SetCollectibles(...)
items.SelectedStack;                // ItemStack?
items.SelectedCode;                 // AssetLocation?
```

What the caller put on a row always wins. `DescribeItemsAutomatically` only fills in a row that was
given no description of its own, so a list of items you have written about stays written about.

### Variants

Opening a row also folds out **every variant of that block, as a list of its own** - one row for
rock, and inside it the granite, the andesite and the chalk, each with the game's icon and tooltip.

It is the same control nested one level deep, and that is also where it stops: the nested list has
`ShowVariants = false`, so a variant opens its description rather than a third list.
`VariantSelected` reports a pick from the inner list, while `SelectionChanged` stays on the kind
that was opened - so a caller can tell "they picked a different kind" from "they picked a variant of
this kind".

The nested list is nothing special to the framework. It is a control on the row's `DetailContent`,
which any row can carry:

```csharp
row.DetailContent = myOwnPanel;     // shown under the facts while this row is open
```

### ItemListViewControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Stacks` | `IReadOnlyList<ItemStack>` | The stacks on offer, in list order. Replace them with `SetStacks` |
| `SelectedStack` | `ItemStack?` | The picked stack, or null when nothing is picked |
| `SelectedCode` | `AssetLocation?` | The code of the picked item - what a mod usually stores and reloads |
| `DescribeItemsAutomatically` | `bool` | Let the detail view describe an item out of the game itself - the same text the tooltip and the handbook show - for a row the caller gave no description. On by default |
| `ShowVariants` | `bool` | Put every variant of the picked thing into its details, as a list of its own. On by default, and off on that nested list |
| `UnscaledVariantListHeight` | `double` | How tall the nested variant list is, in author units |
| `VariantsHeading` | `string?` | The caption over the nested list. Null leaves it off |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ItemListViewControl(_Name, _Margin)` | constructor | An empty item list at the default size |
| `SetStacks(stacks)` | `void` | Sets the stacks on offer. The selection is kept when the same row survives and cleared otherwise, exactly as in `SetItems` |
| `SetCollectibles(collectibles)` | `void` | The same from collectibles, which is how a caller usually has them |
| `SelectByCode(code)` | `bool` | Picks the row holding this code, if it is on offer |
| `FillDetails(view, item)` | `protected override void` | Describes the picked item out of the game, unless the caller already described it, and hangs the variant list under it |

#### Events

| event | argument | meaning |
|---|---|---|
| `VariantSelected` | `ListViewSelectionEventArgs` | Raised when a row of the nested variant list is picked. The outer list's own `SelectionChanged` stays on the kind that was opened |

---

## TreeViewControl and TreeNode

A tree is a list whose rows fold out. The nodes are data, not controls - the rows are made from
whatever is visible right now, so a tree of ten thousand nodes with three of them open costs three
rows.

```csharp
var tree = new TreeViewControl { Size = new PointD(200, 190), IsAutoSize = false };

TreeNode rocks = tree.AddNode("Rocks");
rocks.Add("Granite", value: "rock-granite");
rocks.Add("Chalk",   value: "rock-chalk");
rocks.Expand();

tree.SelectionChanged += (s, e) => capi.ShowChatMessage(e.Node?.Text);
```

![A tree with a branch open inside another branch, one node picked and one hovered](https://raw.githubusercontent.com/DrakenRolle/ModernVintageGUI/master/docs/images/readme-tree-view.png)

Clicking the triangle folds a branch, clicking anywhere else picks the node. The row is one hit
target - it has to be, or the caption would take the click meant for the row - so which of the two
happened is worked out from where in the row the click landed.

Every change to the nodes rebuilds the rows. `BeginUpdate` and `EndUpdate` hold them still while a
batch of nodes is added, and rebuild once at the end.

### Keyboard

Right folds a branch out, Left folds it in and then walks to the parent - and because folding the
parent in takes the current row off the tree, the focus is handed to the parent's row by hand,
which is where the player now is.

Up and Down are deliberately left alone. They are the dialog's own focus movement, and in a tree
that is exactly the visible rows in exactly the right order. See
[Tab order](Input-Focus-and-Rendering#tab-order).

### TreeViewControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Nodes` | `IReadOnlyList<TreeNode>` | The roots of the tree, in order |
| `SelectedNode` | `TreeNode?` | The picked node, or null when nothing is picked |
| `SelectedValue` | `object?` | The payload the caller attached to the picked node |
| `VisibleNodes` | `IEnumerable<TreeNode>` | The nodes that are visible right now, top to bottom |
| `RowStyle` | `DropdownRowStyle` | How the rows are laid out. `Auto` - the default - gives a tree that has an item stack anywhere in it the roomy handbook rows |
| `RowStriping` | `bool` | Shade every other visible row a touch differently. **Off** by default, unlike a flat list: a tree already gives the eye an indent to follow |
| `UnscaledDefaultWidth` | `const double` | What the tree is sized to when the caller says nothing, in author units |
| `UnscaledDefaultHeight` | `const double` | The same for its height |
| `UnscaledIndent` | `const double` | How far one level is indented, in author units |
| `UnscaledExpanderWidth` | `const double` | The column the expander triangle sits in, left of the icon column |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new TreeViewControl(_Name, _Margin)` | constructor | An empty tree at the default size |
| `AddNode(node)` | `TreeNode` | Adds a root node |
| `AddNode(text, value, iconName)` | `TreeNode` | Adds a plain caption root, the everyday case |
| `SetNodes(nodes)` | `void` | Replaces the roots. The selection is kept when the picked node is still somewhere in the new tree and cleared otherwise |
| `Clear()` | `void` | Empties the tree and clears the selection |
| `ExpandAll()` | `void` | Folds out every branch of the tree |
| `CollapseAll()` | `void` | And folds them all back in |
| `Select(node)` | `void` | Picks a node; null clears the selection |
| `SelectByValue(value)` | `bool` | Picks the first node whose `Value` matches |
| `FocusNode(node)` | `void` | Gives the keyboard to the row showing this node, if it is visible. Used where a change moves the focus somewhere the player did not ask for |
| `BeginUpdate()` | `void` | Holds the rows still while a batch of nodes is added |
| `EndUpdate()` | `void` | Ends a `BeginUpdate`, rebuilding if anything asked for it |

#### Events

| event | argument | meaning |
|---|---|---|
| `SelectionChanged` | `TreeNodeEventArgs` | Raised when the picked node changes, by click, by keyboard or from code |
| `NodeActivated` | `TreeNodeEventArgs` | Raised when a node is clicked or Entered. Fires for a click on the same node again, unlike `SelectionChanged`, and not for a click on an expander - opening a branch is not picking it |
| `NodeExpandedChanged` | `TreeNodeEventArgs` | Raised when a branch is folded out or back in |

### TreeNode

One node of a tree, and the branch hanging under it. A node is data, not a control.

#### Properties

| property | type | meaning |
|---|---|---|
| `Text` | `string` | The caption |
| `IconName` | `string?` | One of the game's [GUI icons](#guiicons), drawn in the icon column |
| `Stack` | `ItemStack?` | An item stack, drawn in the icon column instead of an icon |
| `Value` | `object?` | Whatever the caller wants to get back out of the selection |
| `Children` | `IReadOnlyList<TreeNode>` | The branch under this node, in order |
| `Parent` | `TreeNode?` | The node this one hangs under, or null for a root |
| `HasChildren` | `bool` | True when there is a branch to fold out |
| `Depth` | `int` | How far this node sits from a root. A root is 0 |
| `IsExpanded` | `bool` | Whether the branch under this node is folded out. Setting it rebuilds the rows of the tree it belongs to, so a mod can open a branch from code |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new TreeNode(text, value, iconName, stack)` | constructor | A node on its own |
| `new TreeNode(text, children, value)` | constructor | A node built straight out of the children it is to hold |
| `Add(child)` | `TreeNode` | Hangs a node under this one and returns it |
| `Add(text, value, iconName)` | `TreeNode` | Adds a plain caption node, the everyday case |
| `Remove(child)` | `void` | Takes one node off the branch |
| `Clear()` | `void` | Takes the whole branch off |
| `Expand()` | `void` | Folds this node out |
| `Collapse()` | `void` | And back in |
| `ExpandAll()` | `void` | Folds out this node and everything under it. One rebuild at the end rather than one per node |
| `CollapseAll()` | `void` | The counterpart |
| `ExpandToHere()` | `void` | Folds out everything between this node and the root, so that it is visible. Does not fold out the node itself - making a node visible and opening it are two different things |
| `Descendants()` | `IEnumerable<TreeNode>` | This node and every node under it, depth first, folded out or not |

### TreeNodeEventArgs

| member | type | meaning |
|---|---|---|
| `Node` | `TreeNode?` | The node, or null when the selection was cleared |
| `Value` | `object?` | Shorthand for the payload the caller attached to the node |
| `new TreeNodeEventArgs(node)` | constructor | Raised by the tree, not built by callers |

### TreeNodeRowControl

One visible node, as a row. Made by the tree and thrown away when the fold changes, so it holds no
state of its own beyond which node it is showing. Derives from [ListRowControl](#listrowcontrol).

| member | type | meaning |
|---|---|---|
| `Node` | `TreeNode` | The node this row is showing |
| `TextLeft` | `protected override double` | The base inset plus this node's indent, which moves the caption and the icon together |
| `DrawRowContent(surface, ctx)` | `protected override void` | The triangle: pointing right at a branch that is folded in, down at one that is folded out, and nothing at all for a node with no branch |
| `OnActivated(e)` | `protected override void` | A click on the expander folds the branch, a click anywhere else picks the node |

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

A pixel is `UnscaledPixelSize` author units across, so it grows with the GUI scale like everything
else - down to a floor of **one screen pixel**, because below that it is not a pixel any more. It is
also rounded to whole screen pixels: a fractional size has Cairo smear one canvas pixel across two
screen ones, and the whole point of this control is that they stay square and hard edged.

### Outlining an area

```csharp
canvas.HighlightColor = new ElementColor(255, 240, 150, 255);   // changeable at any time
canvas.HighlightAreaAt(x, y);                                   // outline what the mouse is over
```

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

### Properties

| property | type | meaning |
|---|---|---|
| `Columns` | `int` | The width of the canvas in pixels |
| `DefaultPixelSize` | `const double` | How wide a pixel is when the constructor is not told otherwise, in author units |
| `Rows` | `int` | Its height in pixels |
| `UnscaledPixelSize` | `double` | How wide one canvas pixel is, in author units |
| `PixelSize` | `double` | What that comes to in screen pixels: whole pixels, never below one |
| `CanvasWidth` | `double` | The whole canvas in screen pixels, which is what the control measures to |
| `CanvasHeight` | `double` | The same for its height |
| `DrawMode` | `bool` | Let the player paint. Off by default, so a canvas that only shows something cannot be scribbled on |
| `DrawColor` | `ElementColor` | What the player paints with |
| `PaintButton` | `EnumMouseButton` | Which button paints. The right one, leaving the left to the dialog around it |
| `ShowGrid` | `bool` | Lines between the pixels, drawn only while there is room for them |
| `GridColor` | `ElementColor` | The colour of those lines |
| `HasHighlight` | `bool` | Whether an area is currently outlined |
| `HighlightedArea` | `Vec2i[]` | The pixels that outline covers |
| `HighlightColor` | `ElementColor` | The outline colour. Changing it repaints straight away |
| `UnscaledHighlightWidth` | `double` | How thick the outline is. Never thicker than a third of a pixel |

### Methods

| method | returns | meaning |
|---|---|---|
| `new PixelCanvasControl(columns, rows, unscaledPixelSize)` | constructor | A canvas of that many pixels, each that many author units across |
| `Resize(columns, rows)` | `void` | Changes the size, keeping what still fits |
| `SetPixel(x, y, colour)` | `void` | One pixel. Out of range is ignored, not thrown at |
| `GetPixel(x, y)` | `ElementColor` | What is at one position |
| `Contains(x, y)` | `bool` | Whether these coordinates are on the canvas |
| `SetPixels(x, y, block)` | `void` | A rectangle, indexed `[row, column]` the way a picture reads |
| `SetPixels(colours)` | `void` | The whole canvas from one row major array |
| `ToArray()` | `ElementColor[]` | The whole canvas as one row major array, for sending it somewhere |
| `Fill(colour)` | `void` | Every pixel to one colour |
| `Clear()` | `void` | Back to empty |
| `TryGetPixelAt(screenX, screenY, out x, out y)` | `bool` | Which pixel a point on the screen is over |
| `SetPixelAtScreen(screenX, screenY, colour)` | `bool` | Paints the pixel under a point on the screen |
| `DrawImage(asset, x, y, width, height)` | `bool` | Stamps an image, scaled down to that many pixels. False without a client |
| `DrawIcon(name, x, y, width, height, colour)` | `bool` | The same for one of the game's [icons](#guiicons) |
| `SetHighlight(pixels, colorSensitive)` | `bool` | Outlines this set. False, and nothing changes, when it does not hang together |
| `HighlightAreaAt(x, y, colorSensitive)` | `bool` | `GetArea` and `SetHighlight` in one, for a hover |
| `ClearHighlight()` | `void` | Takes the outline away |
| `GetArea(x, y, colorSensitive)` | `Vec2i[]` | The area a pixel belongs to, walked out over its neighbours |
| `AreConnected(pixels)` | `static bool` | Whether a set hangs together edge to edge at all |
| `ToImageSurface(scale)` | `ImageSurface` | A fresh image of the canvas, at whole pixel nearest neighbour scale. Yours to dispose |
| `SavePng(path, scale)` | `void` | The same picture, written to a file |
| `ToArgb()` | `int[]` | The raw pixels, for handing them to something else |

### Events

| event | argument | meaning |
|---|---|---|
| `PixelPainted` | `PixelPaintedEventArgs` | Every pixel that changed, with `X`, `Y`, `Color` and `ByPlayer` saying who changed it |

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

`ItemSlotControl` draws one slot: the vanilla frame, the stack, its count, and the hover ring.

It implements `IItemTooltipSource`, which is what puts the game's own item tooltip on it.

The item and its count are **not** drawn on the dialog surface. They are stacks, so they are drawn
per frame in `GenerateInteractiveRenderData` at a depth above the surface - the frame is on the
surface, what sits in it is not. Depth is also why the count of a hovered slot used to appear over
the stack on the cursor: the game draws a stack size 100 units nearer than its stack, so the carried
one has to clear that by more than 100. The constants that keep those layers apart are on
`CustomDialogElement` and listed under
[Input, Focus and Rendering](Input-Focus-and-Rendering).

### InventoryGridControl

#### Properties

| property | type | meaning |
|---|---|---|
| `Columns` | `int` | How many slots per row. The number of rows follows from the slot count, the way GuiElementItemSlotGridBase derives it from cols and the inventory size |
| `Slots` | `IReadOnlyList<ItemSlotControl>` | The slot controls, in grid order. Managed by the grid, not by the caller |
| `Rows` | `int` | How many rows the current slot count needs |
| `UnscaledInset` | `const double` | The lattice sits this far inside the grid on every side, so the selection ring of the outermost slots has room |
| `Inventory` | `IInventory?` | The inventory the grid is showing - the one it was given, or the one it made for itself when it was built with internalInventory: true |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new InventoryGridControl(columns, _Name, internalInventory, slotCount)` | constructor | Give the grid an inventory of its own instead of being handed one |
| `SingleSlot(name)` | `static InventoryGridControl` | A single slot the player can put one thing into, backed by an inventory of its own. The 1x1 case of the grid, named so a caller does not have to spell it out |
| `SetSlotCount(count)` | `void` | Fills the grid with empty slots. Use this for a fixed size grid whose contents are assigned later through `Slots` |
| `SetInventory(access)` | `void` | Binds the grid to an inventory. The `ModInventoryAccess` overload is the usual one; the long one takes an inventory the caller already has and the packet sink for it |
| `SetInventory(inventory, capi, sendPacket, announceOpen)` | `void` | For an inventory the caller already has: it takes the packet sink for slot moves and whether to announce the open. `ModInventoryAccess` is the usual way in |
| `OnDialogShown()` | `override void` | Announces the inventory as opened, unless somebody else already has it open |
| `OnDialogHidden()` | `override void` | Closes the inventory when the dialog goes away |
| `InternalInventoryName(dialogName, controlName)` | `static string` | The name the grid's own inventory is stored under, built from the dialog and the control so it is the same one every session |
| `CalculateSize()` | `override PointD` | The grid measures to its full lattice - every row, including the ones that will be scrolled out of sight |
| `NormalizeChildrenByDelta()` | `override void` | Slots keep their own size. The normalization that stretches children to the width of their container is right for a list of rows and wrong for a grid of fixed squares |
| `CalculateAllPositions()` | `override void` | Arrange pass: gives the control and everything under it its final position |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the control onto the dialog surface |

#### Events

| event | argument | meaning |
|---|---|---|
| `SlotClicked` | `ItemSlotEventArgs` | Raised when a slot is clicked, with the slot and the mouse arguments |
| `SlotEnter` | `ItemSlotEventArgs` | Raised when the cursor enters a slot. Useful for a tooltip |
| `SlotChanged` | `InventorySlotChangedEventArgs` | Raised when the contents of a slot change, whoever changed them - a click in this grid, a shift click from the player's bag, a hopper, another player in a shared inventory, or the server correcting this client |
| `ItemPutIn` | `InventorySlotChangedEventArgs` | Something arrived in a slot. See `ItemPutIn` |
| `ItemTakenOut` | `InventorySlotChangedEventArgs` | Something left a slot. See `ItemTakenOut` |

### ItemSlotControl

#### Properties

| property | type | meaning |
|---|---|---|
| `UnscaledSlotSize` | `const double` | GuiElementPassiveItemSlot.unscaledSlotSize |
| `UnscaledSlotPadding` | `const double` | GuiElementItemSlotGridBase.unscaledSlotPadding - the gap between two slots |
| `UnscaledItemSize` | `const double` | GuiElementPassiveItemSlot.unscaledItemSize - the size the stack is rendered at, which is a good deal smaller than the slot it sits in |
| `UnscaledHighlightOverhang` | `const double` | How far outside the slot the selection ring is *drawn*, in author units - the offset of its path, not how far its ink reaches |
| `UnscaledHighlightLineWidth` | `const double` | How thick that ring is stroked |
| `UnscaledHighlightReach` | `const double` | How far the ink of the selection ring actually reaches outside the slot: the offset of the path plus half the stroke, because Cairo centres a stroke on its path |
| `Slot` | `ItemSlot?` | The inventory slot shown here, or null for an empty decorative slot |
| `IsHighlighted` | `bool` | Draw the vanilla active-slot ring around this slot |
| `SlotIndex` | `int` | Index of this slot inside its grid. Handed to the grid events |
| `TooltipSlot` | `ItemSlot?` | The slot the game's item tooltip is read from - this slot itself |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ItemSlotControl(_Name, _SlotIndex)` | constructor | A slot with no inventory behind it yet |
| `HitTestRecursive(control, localX, localY)` | `override UIControl?` | A slot is one piece. It has no children today, but if a subclass adds an overlay it must not start swallowing the clicks meant for the slot |
| `CalculateSize()` | `override PointD` | Measure pass: works out how much room the control needs and stores it in `CalculatedSize` |
| `GenerateRenderData(surface, ctx)` | `override void` | Draws the control onto the dialog surface |
| `GenerateInteractiveRenderData(api, deltaTime)` | `override void` | The item stack. Nothing here can go into the dialog surface: the game animates stacks and draws them from the item atlas rather than as a bitmap |

### ItemSlotEventArgs

#### Properties

| property | type | meaning |
|---|---|---|
| `SlotControl` | `ItemSlotControl` | The control that was clicked |
| `SlotIndex` | `int` | Its position in the grid, counting left to right then top to bottom |
| `Slot` | `ItemSlot?` | The inventory slot behind it, if the grid was given an inventory |
| `Mouse` | `MouseEventArgs` | Which button, and where - the original mouse arguments |

#### Methods

| method | returns | meaning |
|---|---|---|
| `new ItemSlotEventArgs(slotControl, mouse)` | constructor | Raised by the grid, not built by callers |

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

The panel is a dialog of its own in the overlay render band rather than a child of the host, and
that is the whole point: a panel drawn inside its host is clipped by the host's surface, so a list
opening at the bottom edge of a dialog is cut off exactly where it needs the room. `Open()` places
it under the owner, or above it when there is no room below.

The content stays yours. Fill it and resize it while the panel is closed, then show it again.

The `padding` argument is not cosmetic: a frame drawn with a stroke has half of that stroke outside
its own box, and without room for that half the popup surface clips it away.

### Properties

| property | type | meaning |
|---|---|---|
| `Dialog` | `CustomDialogElement?` | The dialog behind the panel, once it has been opened at least once |
| `IsOpen` | `bool` | Whether the panel is showing |

### Methods

| method | returns | meaning |
|---|---|---|
| `new PopupHost(owner, content, name, padding)` | constructor | The control the panel opens next to |
| `Open()` | `bool` | Shows the panel under the owner, or above it when there is no room below - which is what makes a picker at the bottom of a dialog usable at all |
| `Close()` | `void` | Hides the panel. The content stays yours and keeps its state |
| `Toggle()` | `void` | Open it when closed, close it when open |
| `Dispose()` | `void` | Disposes the dialog behind the panel. The content is not disposed |

### Events

| event | argument | meaning |
|---|---|---|
| `Opened` | `EventArgs` | Raised after the panel has been shown and placed |

---

## GuiIcons

The game's icons, by name, for `ButtonControl.IconName` and `ImageControl.IconName`.

```csharp
button.IconName = GuiIcons.MenuIcon;    // a constant, so a typo is a build error

GuiIcons.Register(capi, "gear", new AssetLocation("mymod:textures/icons/gear.svg"));
button.IconName = "gear";
```

It is a shortcut, not a gate. `Exists` never stops an icon being drawn - a name it does not know is
still handed to the game, because another mod may have registered it after this list was taken.
Nothing here has to be extended to use a new icon: `IconUtil.CustomIcons` is a public dictionary and
`Register` writes into it, which is the same door the game uses for its own.

An unknown name warns **once** into the log rather than every frame. `DrawIconInt` fails silently,
so without that warning a mistyped icon name looks like a control that simply refuses to draw one.

### Properties

| property | type | meaning |
|---|---|---|
| `Airbrush`, `Apple`, `Basket`, `Belt`, `Boots`, `Bracers`, `Brush`, `Cape`, `Cursor`, `Dice`, `Eraser`, `Erode`, `FloodFill`, `Gloves`, `GrowShrink`, `Handheld`, `Hat`, `Health`, `Import`, `Lake`, `Left`, `Line`, `Mask`, `Medal`, `MenuIcon`, `Necklace`, `None`, `Offhand`, `Pullover`, `RaiseLower`, `Redo`, `Repeat`, `Right`, `Ring`, `Select`, `Shirt`, `Tree`, `Trousers`, `Undo` | `const string` | Shortcuts for the icons the game ships, so a typo is a build error rather than a control that draws nothing |
| `BuiltIn` | `static IReadOnlyCollection<string>` | The built in names, read out of the running game rather than written down here |

### Methods

| method | returns | meaning |
|---|---|---|
| `Register(capi, name, svg)` | `static void` | Registers an SVG from the mod's assets under a name. Overwrites a name that is already taken, which is what lets a mod replace one of the game's icons on purpose |
| `Register(capi, name, renderer)` | `static void` | The same for an icon drawn by hand rather than loaded from an asset |
| `IsCustom(capi, name)` | `static bool` | Whether a name has been registered by this mod or any other |
| `Available(capi)` | `static IEnumerable<string>` | Every name that will draw something right now: the game's own plus everything registered. Handy for a dropdown of icons, or for checking a configured name |
| `Exists(capi, name)` | `static bool` | Whether this name is likely to draw |

---

`UIManager`, which routes input into these controls and decides which dialog is on top, is
described under [Input, Focus and Rendering](Input-Focus-and-Rendering).
