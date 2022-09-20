The circle marker is used to draw circles on the map.

### API Components

* `center` - the location on the map ([[Point|Marker-Point]])
* `radius` - radius of the circle (double)
* `options`* - options for drawing the circle ([[Options|Marker-Options]])

### API Examples

```java
Circle circle = new Circle(new Point(0, 0), 10.0D)
    .setOptions(Options.builder()
        .strokeColor(0xFF0000FF)
        .fillColor(0x330000FF)
        .tooltipContent("Sample text!")
        .build()
    );
```

### JSON Structure

Extended JSON:
```jsonc
[
  "circ",
  [
    [
      0,   /* center X */
      0    /* center Z */
    ],
    10.0   /* radius */
  ],
  [/*options*/]
]
```

Condensed JSON:
```jsonc
["circ",[[0,0],10],[/*options*/]]
```
