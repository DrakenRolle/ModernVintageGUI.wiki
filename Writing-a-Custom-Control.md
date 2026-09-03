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
- Add a scenario to `ZLayoutHarness/Scenarios.cs` - it will then be checked for idempotence,
  collapsed controls, sibling overlap and correct scaling, and rendered to PNG.

What the harness cannot cover is anything that only exists at runtime in the game: the Harmony
patches, the real mouse grab, focus and depth against vanilla dialogs, and GPU uploads.
