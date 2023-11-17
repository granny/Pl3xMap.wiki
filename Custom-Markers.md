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

All your custom markers live in the `markers/` directory.
It automatically gets populated with folders that correspond to the "worlds" or "dimensions" that are available in your server.
Each JSON file is treated as it's own "layer" that can hold multiple markers.
Below is what it would look like if you created a `custom_square.json` "layer" that appears in the `world` world.

You can run `/map reload` to update the map with your new markers anytime you make any changes.

### Example

#### JSON File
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

### Marker 
![Shows an image of a custom square marker that appears on the webmap](images/custom_square.png)
