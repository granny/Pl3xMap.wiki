## File Structure

<pre>
📁Pl3xMap
├─── <a href="colors.yml">colors.yml</a>
├─── <a href="config.yml">config.yml</a>
├─ 📁layers
│    ├── <a href="players.yml">players.yml</a>
│    ├── <a href="spawn.yml">spawn.yml</a>
│    └── <a href="worldborder.yml">worldborder.yml</a> &lt;-- you are here
├─ 📁locale
│    └── <a href="lang-en.yml">lang-en.yml</a>
├─ 📁markers
│    └── 📁 &lt;world directories&gt;
│           └── <a href="Custom-Markers">&lt;custom marker&gt;</a>
└─ 📁web
     └── &lt;webmap files&gt;
</pre>

## worldborder.yml

```yaml
settings:
  # Shows vanilla world border on the map.
  enabled: true
  layer:
    # Whether the vanilla world border layer control shows up in the layers list or not.
    show-controls: true
    # Whether the vanilla world border layer should be hidden (toggled off) by default.
    default-hidden: false
    # Priority order vanilla world border layer shows up in the layers list.
    # (lower values = higher in the list)
    priority: 30
    # Z-Index order vanilla world border layer shows up in the map.
    # (higher values are drawn on top of lower values)
    z-index: 500
    # How often (in seconds) to update the marker.
    # Setting to 0 is the same as setting it to 1.
    update-interval: 30
    # Whether to push this layer through SSE or not.
    live-update: true
  style:
    stroke:
      # Stroke color (#AARRGGBB)
      color: '#FFFF0000'
      # Stroke weight (thickness)
      weight: 3
```
