## File Structure

<pre>
📁Pl3xMap
├─── <a href="colors.yml.md">colors.yml</a>
├─── <a href="config.yml.md">config.yml</a>
├─ 📁layers
│    ├── <a href="players.yml.md">players.yml</a>
│    ├── <a href="spawn.yml.md">spawn.yml</a>
│    └── <a href="worldborder.yml.md">worldborder.yml</a> &lt;-- you are here
├─ 📁locale
│    └── <a href="lang-en.yml.md">lang-en.yml</a>
├─ 📁markers
│    └── 📁 &lt;world directories&gt;
│           └── <a href="Custom-Markers.md">&lt;custom marker&gt;</a>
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
  style:
    stroke:
      # Stroke color (#AARRGGBB)
      color: '#FFFF0000'
      # Stroke weight (thickness)
      weight: 3
```
