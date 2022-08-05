The rectangle marker is used to draw rectangles on the map.

### API Components

* `point1` - the first point of the rectangle (Point)
* `point2` - the second point of the rectangle (double)
* `options`* - options for drawing the rectangle (Options)  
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
Rectangle rectangle = new Rectangle(new Point(0, 0), new Point(10, 10))
rectangle.setOptions(new Options.Builder()
        .setStrokeWeight(3)
        .setStrokeColor(0xFF0000FF)
        .setFillType(Fill.Type.EVENODD)
        .setFillColor(0x330000FF)
        .setTooltipType(Tooltip.Type.CLICK)
        .setTooltipString("You clicked a rectangle!")
        .setTooltipOffset(Point.ZERO)
        .build()
    );
```

### JSON Structure

Extended JSON:
```json
[
  "rect",
  [
    [0, 0],
    [10, 10]
  ],
  [
    [3, 4278190335],
    [1, 855638271],
    [0, "You clicked a rectangle!", [0, 0]]
  ]
]
```

Condensed JSON:
```json
["rect",[[0,0],[10,10]],[[3,4278190335],[1,855638271],[0,"You clicked a rectangle!",[0,0]]]]
```