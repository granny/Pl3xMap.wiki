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
│           └── <a href="Custom-Markers.md">&lt;custom marker&gt;</a> &lt;-- you are here
└─ 📁web
     └── &lt;webmap files&gt;
</pre>

## How to create your own custom markers

Each JSON file is treated as it's own layer for whichever world directory you place the file in `markers/`. You can add multiple markers in one layer under the `markers` option shown below.

TODO: Make this page better

### Example:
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
