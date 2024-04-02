## File Structure

<pre>
📁Pl3xMap
├─── <a href="colors.yml">colors.yml</a>
├─── <a href="config.yml">config.yml</a>
├─ 📁layers
│    ├── <a href="players.yml">players.yml</a>
│    ├── <a href="spawn.yml">spawn.yml</a>
│    └── <a href="worldborder.yml">worldborder.yml</a>
├─ 📁locale
│    └── <a href="lang-en.yml">lang-en.yml</a>
├─ 📁markers
│    └── 📁 &lt;world directories&gt;
│           └── <a href="Custom-Markers">&lt;custom marker&gt;</a> &lt;-- you are here
└─ 📁web
     └── &lt;webmap files&gt;
</pre>

## How to create your own custom markers

> [!IMPORTANT]
> This section covers an *advanced* feature of Pl3xMap and assumes a good understanding of how JSON works. If you are not familiar with JSON, it is recommended to gain some knowledge before proceeding with custom markers configuration.

All your custom markers live in the `markers/` directory.
It automatically gets populated with folders that correspond to the "worlds" or "dimensions" that are available in your server.
Each JSON file is treated as it's own "layer" that can hold multiple markers.

You can run `/map reload` to update the map with your new markers anytime you make any changes.

## Layer JSON file

### Layer object

| Key              | Description                                                                                                                                                                                                    | Type                       | Required |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | :------: |
| `key`            | Key for the layer. This is a unique identifier.                                                                                                                                                                | string                     |    ✅    |
| `label`          | Label of the layer.                                                                                                                                                                                            | string                     |    ✅    |
| `updateInterval` | Layer's update interval (in seconds).                                                                                                                                                                          | integer                    |    -     |
| `showControls`   | Whether to show the layer in the control box.                                                                                                                                                                  | boolean                    |    -     |
| `defaultHidden`  | Whether the layer is hidden by default in the control box.                                                                                                                                                     | boolean                    |    -     |
| `priority`       | The indexed order for this layer in the control box. Falls back to alphanumeric ordering based on label if there are order conflicts.                                                                          | integer                    |    -     |
| `zIndex`         | The z-index for this layer. Used in determining what layers are visually on top of other layers. Falls back to alphanumeric ordering based on name if there are order conflicts. Defaults to `priority` value. | integer                    |    -     |
| `pane`           | The map pane for the layer.                                                                                                                                                                                    | string                     |    -     |
| `css`            | The custom CSS to add for this layer.                                                                                                                                                                          | string                     |    -     |
| `markers`        | Array of markers to display in the layer.                                                                                                                                                                      | [Marker](#marker-object)[] |    -     |

### Marker object

| Key       | Description                        | Type                                                | Required |
| --------- | ---------------------------------- | --------------------------------------------------- | :------: |
| `type`    | The type identifier of the marker. | (string)[Marker type identifier](#type-identifiers) |    ✅    |
| `data`    | Marker data object.                | [Data](#data-object)                                |    ✅    |
| `options` | Marker options object.             | [Options](#options-object)                          |    -     |

#### Type identifiers

| Marker type   | Identifier  |
| ------------- | ----------- |
| Circle        | `circ`      |
| Ellipse       | `elli`      |
| Icon          | `icon`      |
| MultiPolygon  | `multipoly` |
| MultiPolyline | `multiline` |
| Polygon       | `poly`      |
| Polyline      | `line`      |
| Rectange      | `rect`      |

#### Data object

The data object differs depending on the marker type.

<details>

<summary>Circle</summary>

| Key      | Description                                      | Type                   | Required |
| -------- | ------------------------------------------------ | ---------------------- | :------: |
| `key`    | Key for the marker. This is a unique identifier. | string                 |    ✅    |
| `center` | Center for the circle.                           | [Point](#point-object) |    ✅    |
| `radius` | Radius of the circle.                            | float                  |    ✅    |
| `pane`   | The map pane for the marker.                     | string                 |    -     |

</details>

<details>

<summary>Ellipse</summary>

| Key      | Description                                                     | Type                   | Required |
| -------- | --------------------------------------------------------------- | ---------------------- | :------: |
| `key`    | Key for the marker. This is a unique identifier.                | string                 |    ✅    |
| `center` | Center for the ellipse.                                         | [Point](#point-object) |    ✅    |
| `radius` | Radius of the ellipse.                                          | float                  |    ✅    |
| `tilt`   | The tilt of the elipse, in degrees, clockwise. Defaults to `0`. | float                  |    -     |
| `pane`   | The map pane for the marker.                                    | string                 |    -     |

</details>

<details>

<summary>Icon</summary>

| Key              | Description                                                                                                                | Type                     | Required |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------ | :------: |
| `key`            | Key for the marker. This is a unique identifier.                                                                           | string                   |    ✅    |
| `point`          | Point on the map for the icon.                                                                                             | [Point](#point-object)   |    ✅    |
| `image`          | The image to use for the icon. This is the filename of a png image in `/web/images/icon/` (without the extension).         | string                   |    ✅    |
| `retina`         | The retina sized image to use for this icon. This image will be used on retina devices. Defaults to `image` value.         | string                   |    -     |
| `size`           | The size of the image.                                                                                                     | [Vector](#vector-object) |    -     |
| `anchor`         | The anchor point of the image relative to its top-left corner.                                                             | [Vector](#vector-object) |    -     |
| `shadow`         | The shadow image to use for the icon. This is the filename of a png image in `/web/images/icon/` (without the extension).  | string                   |    -     |
| `shadowRetina`   | The retina sized shadow image to use for this icon. This image will be used on retina devices. Defaults to `shadow` value. | string                   |    -     |
| `shadowSize`     | The size of the shadow image.                                                                                              | [Vector](#vector-object) |    -     |
| `shadowAnchor`   | The anchor point of the shadow image relative to its top-left corner.                                                      | [Vector](#vector-object) |    -     |
| `rotationAngle`  | The rotation angle, in degrees, clockwise.                                                                                 | float                    |    -     |
| `rotationOrigin` | The rotation origin, as a transform-origin CSS rule.                                                                       | string                   |    -     |
| `pane`           | The map pane for the marker.                                                                                               | string                   |    -     |

</details>

<details>

<summary>MultiPolygon</summary>

| Key        | Description                                                      | Type                  | Required |
| ---------- | ---------------------------------------------------------------- | --------------------- | :------: |
| `key`      | Key for the marker. This is a unique identifier.                 | string                |    ✅    |
| `polygons` | The list of polygons in this multi-polygon. See `Polygon` below. | [Polygon](#polygon)[] |    ✅    |
| `pane`     | The map pane for the marker.                                     | string                |    -     |

</details>

<details id="polygon">

<summary>Polygon</summary>

| Key         | Description                                                  | Type                    | Required |
| ----------- | ------------------------------------------------------------ | ----------------------- | :------: |
| `key`       | Key for the marker. This is a unique identifier.             | string                  |    ✅    |
| `polylines` | The list of polylines in this polygon. See `Polyline` below. | [Polyline](#polyline)[] |    ✅    |
| `pane`      | The map pane for the marker.                                 | string                  |    -     |

</details>

<details id="polyline">

<summary>Polyline</summary>

| Key      | Description                                                                                                              | Type                     | Required |
| -------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------ | :------: |
| `key`    | Key for the marker. This is a unique identifier.                                                                         | string                   |    ✅    |
| `points` | The list of points in this polyline. The last point does not need to be the same as the first point added for a polygon. | [Point](#point-object)[] |    ✅    |
| `pane`   | The map pane for the marker.                                                                                             | string                   |    -     |

</details>

<details>

<summary>Rectangle</summary>

| Key      | Description                                      | Type                   | Required |
| -------- | ------------------------------------------------ | ---------------------- | :------: |
| `key`    | Key for the marker. This is a unique identifier. | string                 |    ✅    |
| `point1` | The first point of this rectangle.               | [Point](#point-object) |    ✅    |
| `point2` | The second point of this rectangle.              | [Point](#point-object) |    ✅    |
| `pane`   | The map pane for the marker.                     | string                 |    -     |

</details>

#### Options object

| Key       | Description              | Type                       |
| --------- | ------------------------ | -------------------------- |
| `stroke`  | Stroke (line thicknesss) | [Stroke](#stroke-object)   |
| `fill`    | Fill                     | [Fill](#fill-object)       |
| `tooltip` | Tooltip: on mouse hover  | [Tooltip](#tooltip-object) |
| `popup`   | Popup: on click          | [Popup](#popup-object)     |

##### Stroke object

| Key          | Description                                                                                                                                        | Default             | Type                                                |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------------------------------------------------- |
| `enabled`    | Whether to draw the stroke.                                                                                                                        | `true`              | boolean                                             |
| `weight`     | The weight of the stroke.                                                                                                                          | `3`                 | integer                                             |
| `color`      | The color of the stroke in argb. Use decimal system. Example: red (#ffff0000) would be `-65536`.                                                   | `4281567487` (blue) | integer                                             |
| `lineCap`    | The shape to be used at the end of the stroke.                                                                                                     | `round`             | (string)[LineCapShape](#stroke-linecapshape-enum)   |
| `lineJoin`   | The shape to be used at the corners of the stroke.                                                                                                 | `round`             | (string)[LineJoinShape](#stroke-linejoinshape-enum) |
| `dashArray`  | The [stroke dash pattern][MDN-stroke-dasharray]. Doesn't work in some old browsers.                                                                | -                   | string                                              |
| `dashOffset` | The [distance into the dash pattern][MDN-stroke-dashoffset] to start the dash. [Doesn't work in some old browsers][MDN-setLineDash-compatibility]. | -                   | string                                              |

###### Stroke LineCapShape enum

See [MDN stroke-linecap][MDN-stroke-linecap].

| Value    | Description                                                                                                                                                                                                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `butt`   | The stroke for each subpath does not extend beyond its two endpoints. On a zero length subpath, the path will not be rendered at all.                                                                                                                                                                        |
| `round`  | At the end of each subpath the stroke will be extended by a half circle with a diameter equal to the stroke width. On a zero length subpath, the stroke consists of a full circle centered at the subpath's point.                                                                                           |
| `square` | At the end of each subpath the stroke will be extended by a rectangle with a width equal to half the width of the stroke and a height equal to the width of the stroke. On a zero length subpath, the stroke consists of a square with its width equal to the stroke width, centered at the subpath's point. |

###### Stroke LineJoinShape enum

See [MDN stroke-linejoin][MDN-stroke-linejoin].

| Value   | Description                                                                                                                                                                    |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `miter` | A sharp corner is to be used to join path segments. The corner is formed by extending the outer edges of the stroke at the tangents of the path segments until they intersect. |
| `round` | A round corner is to be used to join path segments.                                                                                                                            |
| `bevel` | A bevelled corner is to be used to join path segments.                                                                                                                         |

##### Fill object

| Key       | Description                                                                                        | Default                          | Type                            |
| --------- | -------------------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------- |
| `enabled` | Whether to fill the path with color. Setting to false will disable filling on polygons or circles. | `true`                           | boolean                         |
| `type`    | The fill type of the fill rule.                                                                    | `evenodd`                        | (string)[Type](#fill-type-enum) |
| `color`   | The fill color of this fill rule. Use decimal system. Example: red (#ffff0000) would be `-65536`.  | <[Stroke](#stroke-object)>.color | integer                         |

###### Fill Type enum

See [MDN fill-rule][MDN-fill-rule].

| Value     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `nonzero` | The value nonzero determines the "insideness" of a point in the shape by drawing a ray from that point to infinity in any direction, and then examining the places where a segment of the shape crosses the ray. Starting with a count of zero, add one each time a path segment crosses the ray from left to right and subtract one each time a path segment crosses the ray from right to left. After counting the crossings, if the result is zero then the point is outside the path. Otherwise, it is inside. |
| `evenodd` | The value evenodd determines the "insideness" of a point in the shape by drawing a ray from that point to infinity in any direction and counting the number of path segments from the given shape that the ray crosses. If this number is odd, the point is inside; if even, the point is outside.                                                                                                                                                                                                                 |

##### Tooltip object

| Key         | Description                                                                                   | Default        | Type                                         |
| ----------- | --------------------------------------------------------------------------------------------- | -------------- | -------------------------------------------- |
| `content`   | The content of the tooltip. HTML is valid here. If null, the tooltip is effectively disabled. | -              | string                                       |
| `pane`      | The map pane where tooltip will be added.                                                     | `tooltipPane`  | string                                       |
| `offset`    | The offset of the tooltip from the marker point.                                              | `{x: 0, z: 0}` | [Point](#point-object)                       |
| `direction` | The direction where to open the tooltip                                                       | `auto`         | (string)[Direction](#tooltip-direction-enum) |
| `permanent` | Whether to open the tooltip permanently or only on mouseover.                                 | `false`        | boolean                                      |
| `sticky`    | Whether the tooltip is sticky or not. A sticky tooltip will stick to and follow the mouse.    | `false`        | boolean                                      |
| `opacity`   | The tooltip opacity percent.                                                                  | `0.9`          | float                                        |

###### Tooltip Direction enum

| Value    | Description                                                                                 |
| -------- | ------------------------------------------------------------------------------------------- |
| `right`  | Opens the tooltip to the right of the anchor.                                               |
| `left`   | Opens the tooltip to the left of the anchor.                                                |
| `top`    | Opens the tooltip above the anchor.                                                         |
| `bottom` | Opens the tooltip below the anchor.                                                         |
| `center` | Opens the tooltip centered on the anchor.                                                   |
| `auto`   | Opens the tooltip either to the right or left according to the tooltip position on the map. |

##### Popup object

| Key                         | Description                                                                                                                                                                            | Default        | Type                   |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ---------------------- |
| `content`                   | The content of the popup. HTML is valid here. If null, the popup is effectively disabled.                                                                                              | -              | string                 |
| `pane`                      | The map pane where the popup will be added. If the pane does not exist, it will be created the first time it is used.                                                                  | `popupPane`    | string                 |
| `offset`                    | The offset of the popup from the marker point.                                                                                                                                         | `{x: 0, z: 7}` | [Point](#point-object) |
| `maxWidth`                  | The maximum width of the popup.                                                                                                                                                        | `300`          | integer                |
| `minWidth`                  | The minimum width of the popup.                                                                                                                                                        | `50`           | integer                |
| `maxHeight`                 | The maximum height of the popup. If set, creates a scrollable container of the given height inside the popup if its content exceeds it.                                                | -              | integer                |
| `autoPan`                   | Whether the map should automatically pan to fit the opened popup.                                                                                                                      | `true`         | boolean                |
| `autoPanPaddingTopLeft`     | The margin between the popup and the top left corner of the map view after auto panning was performed. If set, overrides the top left values of autoPanPadding.                        | -              | [Point](#point-object) |
| `autoPanPaddingBottomRight` | The margin between the popup and the bottom right corner of the map view after auto panning was performed. If set, overrides the bottom right values of autoPanPadding.                | -              | [Point](#point-object) |
| `autoPanPadding`            | The margin between the popup and the map view after auto panning was performed. This is the equivalent of the same values in both autoPanPaddingTopLeft and autoPanPaddingBottomRight. | `{x: 5, z: 5}` | [Point](#point-object) |
| `keepInView`                | Whether the popup should stay in view. If set to true, it will prevent users from panning the popup off the screen while it is open.                                                   | `false`        | boolean                |
| `closeButton`               | Whether the popup has a close button.                                                                                                                                                  | `true`         | boolean                |
| `autoClose`                 | Whether the popup automatically closes when another popup is opened.                                                                                                                   | `true`         | boolean                |
| `closeOnEscapeKey`          | Whether the popup closes with the escape key.                                                                                                                                          | `true`         | boolean                |
| `closeOnClick`              | Whether the popup closes when the map is clicked.                                                                                                                                      | `true`         | boolean                |

### Point object

| Key | Description                    | Type |
| --- | ------------------------------ | ---- |
| `x` | The x coordinate of the point. | int  |
| `z` | The z coordinate of the point. | int  |

### Vector object

| Key | Description                | Type  |
| --- | -------------------------- | ----- |
| `x` | The x value of the vector. | float |
| `z` | The z value of the vector. | float |

## Example

### JSON File

```json
# Pl3xMap/markers/world/custom_square.json
{
    "key": "custom_square",
    "label": "Custom Square",
    "updateInterval": 30,
    "showControls": true,
    "defaultHidden": false,
    "priority": 10,
    "zIndex": 500,
    "markers": [
        {
            "type": "line",
            "data": {
                "key": "custom_square",
                "points": [
                    {
                        "x": -500,
                        "z": -500
                    },
                    {
                        "x": 500,
                        "z": -500
                    },
                    {
                        "x": 500,
                        "z": 500
                    },
                    {
                        "x": -500,
                        "z": 500
                    },
                    {
                        "x": -500,
                        "z": -500
                    }
                ]
            },
            "options": {
                "stroke": {
                    "weight": 3,
                    "color": -65536
                },
                "tooltip": {
                    "content": "Square",
                    "direction": 2,
                    "sticky": true
                }
            }
        }
    ]
}
```

#### Result

![Shows an image of a custom square marker that appears on the webmap](images/custom_square.png)

<!-- MDN links -->
[MDN-stroke-dasharray]: https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray
[MDN-stroke-dashoffset]: https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset
[MDN-setLineDash-compatibility]: https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D/setLineDash#Browser_compatibilit
[MDN-stroke-linecap]: https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap
[MDN-stroke-linejoin]: https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin
[MDN-fill-rule]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill-rule
