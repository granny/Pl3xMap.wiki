The circle marker is used to draw circles on the map.

### API Components

* `center` - the location on the map (Point)
* `radius` - radius of the circle (double)
* `options`* - options for drawing the circle (MarkerOptions)  
*_if options are not provided (or set to null) then the following default options will be used:_
    * `stroke`
      * `weight`: `3`
      * `color`: `-65536` (0xFFFF0000)
    * `fill`
      * `type`: `EVENODD`
      * `color`: `872349696` (0x33FF0000)
    * `tooltip`:
      * _no tooltip is set by default_

### API Examples

```java
Circle circle = new Circle.Builder()
        .setCenter(new Point(10, 10))
        .setRadius(10.0D)
        .build();
MarkerOptions options = new MarkerOptions.Builder()
        .setStrokeWeight(3)
        .setStrokeColor(0xFF0000FF)
        .setFillType(Fill.Type.EVENODD)
        .setFillColor(0x330000FF)
        .setTooltipType(Tooltip.Type.CLICK)
        .setTooltipString("You clicked me!")
        .setTooltipOffset(Point.ZERO)
        .build();
circle.setOptions(options);
```

### JSON Structure

Extended JSON:
```json
[
  "circ",
  [
    [0, 0],
    10
  ],
  [
    [3, -65536],
    [1, 872349696],
    [0, "You clicked a circle!", [0, 0]]
  ]
]
```

Condensed JSON:
```json
["circ",[[0,0],10],[[3,-65536],[1,872349696],[0,"You clicked a circle!",[0,0]]]]
```