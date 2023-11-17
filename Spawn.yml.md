## File Structure

<pre>
📁Pl3xMap
├─── <a href="colors.yml.md">colors.yml</a>
├─── <a href="config.yml.md">config.yml</a>
├─ 📁layers
│    ├── <a href="players.yml.md">players.yml</a>
│    ├── <a href="spawn.yml.md">spawn.yml</a> &lt;-- you are here
│    └── <a href="worldborder.yml.md">worldborder.yml</a>
├─ 📁locale
│    └── <a href="lang-en.yml.md">lang-en.yml</a>
├─ 📁markers
│    └── 📁 &lt;world directories&gt;
│           └── <a href="Custom-Markers.md">&lt;custom marker&gt;</a>
└─ 📁web
     └── &lt;webmap files&gt;
</pre>

## spawn.yml

```yaml
settings:
  # Show spawn icon on the map.
  enabled: true
  layer:
    # Whether the spawn layer control shows up in the layers list or not.
    show-controls: true
    # Whether the spawn layer should be hidden (toggled off) by default.
    default-hidden: false
    # Priority order spawn layer shows up in the layers list.
    # (lower values = higher in the list)
    priority: 10
    # Z-Index order spawn layer shows up in the map.
    # (higher values are drawn on top of lower values)
    z-index: 500
  # The spawn icon.
  # Icon must be in the web/images/icon/ directory.
  icon: spawn
```
