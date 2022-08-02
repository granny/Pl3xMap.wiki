Here we will describe the various marker types and how to use them.

### Marker Types

[[Circle|Circle-Marker]]  
[[Ellipse|Ellipse-Marker]]  
[[Icon|Icon-Marker]]  
[[Polygon|Polygon-Marker]]  
[[Polyline|Polyline-Marker]]  
[[Rectangle|Rectangle-Marker]]

### Marker Options

Every marker has the ability to have extra options added to them. These are common among all markers, so they have been separated into their own MarkerOptions class.

There are 3 basic parts to these options: stroke, fill, tooltip.

#### Stroke

Stroke is the outline of the marker. By default, all markers (except icon) have a solid red (0xFFFF0000) stroke with weight 3.

* `weight`- this is the thickness of the outline drawn, in pixels (int)
* `color`- this is the color in argb format (int)

#### Fill

Fill is the filled color of the marker. By default, all markers (except icon) have a translucent red (0x33FF0000) fill of type `EVENODD`.

* `type`- this is the type of fill algorithm to use. Choices are `NONZERO` or `EVENODD`. These options are [described in detail here](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill-rule).
* `color`- this is the color in argb format (int)

#### Tooltip

Tooltip is a popup tooltip with information of the marker. By default, all markers have no tooltip.

* `type`- this is the type of tooltip to use. Choices are `HOVER` or `CLICK`.
* `string`- this is the string of text to put in the popup tooltip. HTML is allowed here.
* `offset`- this is the offset of the tooltip. This will offset where the tooltip gets drawn compared to the marker's location point.

