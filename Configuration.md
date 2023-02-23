#  Configuration File

#  Page not finished

# **Language**
The language file to use from the locale folder.
 Example language-file: lang-en.yml
  **web-directory**
Section Needed

#  **Image Format**
The format for the world map to use
Valid options:png
  **internal-webserver**
Section needed

#  **The Map Ip and Port**
The Bind for the IP should be left as 0.0.0.0 for most. This will have the IP for the web map be the same IP as your server

The port should the same as the port in the server IP for some servers, for others you might have to make a extra allocation for the port and use the port for that. If you are confused on this ask your server provider
#  **world-settings**

Section needed

      renderers:
        basic: overworld_basic
      # The number of threads to use for loading and scanning chunks.
      # Value of -1 will use 50% of the available cores. (recommended)
      render-threads: -1
      # Enables blending of biome grass/foliage/water colors similar to
      # the client's biome blending option.
      # Note: This may slow down your renders quite drastically if enabled.
      # Values are in range 0-7
      biome-blend: 1
      # Skylight value for world.
      # Values are 0-15 with 0 being darkest and 15 being full bright.
      skylight: 3
      # Enable translucent fluids.
      # This will make the fluids look fancier and translucent
      # so you can see the blocks below in shallow fluids.
      translucent-fluids: true
      # Enable translucent glass.
      # This will make the glass look fancier and translucent
      # so you can see the blocks below.
      translucent-glass: true
      # Type of heightmap to render.
      # MODERN is a clearer, more detailed view.
      # OLD_SCHOOL is the old type from v1.
      # EVEN_ODD makes every other Y layer darker, like Dynmap.
      heightmap-type: Old_SCHOOL
      background:
        # How often (in seconds) to check the queue for any chunks needing
        # updates. This is what updates your map as changes happen in the
        # world. Setting this too low may cause the background renderer to
        # run non-stop. Setting this too high may cause a delay in seeing
        # updates on your map. Use 0 value to disable this feature.
        interval: 5
        # The maximum amount of regions to render from the queue at
        # a time. Setting this too low may cause the queue to become
        # quite large and delay updates from showing on the map.
        # Setting this too high may cause the background renderer to
        # run non-stop.
        max-chunks-per-interval: 5
    ui:
      # The display name of the world in the world list.
      # Use <world> to use the official world name.
      display-name: <world>
      # The order of the world in the world list
      order: 0
      # Shows the footer attributes
      attribution: true
      # The display position for the blockinfo box
      blockinfo: bottomleft
      # The display position for the coordinates box
      coords: bottomcenter
      # The display position for the link box
      link: bottomright
    zoom:
      # The default zoom when loading the map in browser.
      # Normal sized tiles (1 pixel = 1 block) are
      # always at zoom level 0.
      default: 0
      # The maximum zoom out you can do on the map.
      # Each additional level requires a new set of tiles
      # to be rendered, so don't go wild here.
      max-out: 4
      # Extra zoom in layers will stretch the original
      # tile images so you can zoom in further without
      # the extra cost of rendering more tiles.
      max-in: 1
    markers:
      spawn:
        # Show the world spawn on the map
        enabled: true
      worldborder:
        # Show the world border on the map
        enabled: true
  world:
    enabled: true
    ui:
      display-name: Overworld
      order: 0
  world_nether:
    enabled: true
    render:
      skylight: 10
    ui:
      display-name: The Nether
      order: 1
  world_the_end:
    enabled: true
    render:
      skylight: 10
    ui:
      display-name: The End
      order: 2
