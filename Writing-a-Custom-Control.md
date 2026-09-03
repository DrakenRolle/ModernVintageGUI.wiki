# Writing a Custom Control


```csharp
public class MyControl : UIControl
{
    public override PointD CalculateSize()
    {
        // Measure. Device pixels; scale author units with LayoutScale.
        PointD measured = new PointD(
            ScaledPadding * 2 + 100 * LayoutScale,
            ScaledPadding * 2 + 20 * LayoutScale);

        CalculatedSize = measured;
        SetLayoutSize(measured);
        return measured;
    }

    public override void GenerateRenderData(ImageSurface surface, Context ctx)
    {
        // Position and Size are already device pixels.
        ctx.Rectangle(Position.X, Position.Y, Size.X, Size.Y);
        ctx.Fill();

        base.GenerateRenderData(surface, ctx);   // draws the children
    }
}
```

Rules worth repeating:

- Do not upload anything to the GPU in `GenerateRenderData` - the dialog uploads the finished
  surface exactly once per refresh.
- Measure reads `ExplicitSize`, arrange writes `SetLayoutSize`.
- Override `HitTestRecursive` if the control is one piece.
- Scale everything you drew in author units.
- Set `IsFocusable` if the player operates the control, and leave it off on its parts - a composite
  that is atomic for the mouse has to be atomic for the keyboard too. Then draw the focus state
  from `GotFocus` / `LostFocus`, in something that is not also written by `Enter` / `Exit`; a
  control can be hovered and focused at the same time.
- Handle keys in `KeyDown`, and set `Handled` **only** for keys you actually used. We run ahead of
  the vanilla hotkey manager, so anything you swallow is a key the player cannot use in the game.
  A control that wants everything anyway overrides `WantsAllKeyboardInput`.
- Add a scenario to `ZLayoutHarness/Scenarios.cs` - it will then be checked for idempotence,
  collapsed controls, sibling overlap and correct scaling, and rendered to PNG. Drive the real
  handlers to render a state (`InvokeEventEnter`, `InvokeGotFocus`) rather than setting colours by
  hand, so the picture shows what the control does and not what it is meant to do.

What the harness cannot cover is anything that only exists at runtime in the game: the Harmony
patches, the real mouse grab, focus and depth against vanilla dialogs, and GPU uploads.
