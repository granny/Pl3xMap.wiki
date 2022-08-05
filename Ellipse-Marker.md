The ellipse marker is used to draw ellipses on the map.

### API Components

* `center` - the location on the map (Point)
* `radiusX` - radiusX of the ellipse (double)
* `radiusZ` - radiusZ of the ellipse (double)
* `options`* - options for drawing the ellipse (Options)  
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
Ellipse ellipse = new Ellipse(new Point(0, 0), 10.0D, 15.0D)
ellipse.setOptions(new Options.Builder()
        .setStrokeWeight(3)
        .setStrokeColor(0xFF0000FF)
        .setFillType(Fill.Type.EVENODD)
        .setFillColor(0x330000FF)
        .setTooltipType(Tooltip.Type.CLICK)
        .setTooltipString("You clicked an ellipse!")
        .setTooltipOffset(Point.ZERO)
        .build()
    );
```

### JSON Structure

Extended JSON:
```json
[
  "elli",
  [
    [0, 0],
    10,
    15
  ],
  [
    [3, 4278190335],
    [1, 855638271],
    [0, "You clicked an ellipse!", [0, 0]]
  ]
]
```

Condensed JSON:
```json
["ello",[[0,0],10,15],[[3,4278190335],[1,855638271],[0,"You clicked an ellipse!",[0,0]]]]
```