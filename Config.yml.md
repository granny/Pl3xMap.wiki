## Config.yml

This page will explain all the options in the `config.yml` file

<pre>
# Click on a setting to learn more about it.

<a href="#settings">settings</a>:
  <a href="#settingsdebug-mode">debug-mode</a>: false
  <a href="#settingslanguage-file">language-file</a>: lang-en.yml
  <a href="#settingsweb-directory">web-directory</a>:
    <a href="#settingsweb-directorypath">path</a>: web
    <a href="#settingsweb-directoryread-only">read-only</a>: false
    <a href="#settingsweb-directorytile-format">tile-format</a>: png
  <a href="#settingsinternal-webserver">internal-webserver</a>:
    <a href="#settingsinternal-webserverenabled">enabled</a>: true
    <a href="#settingsinternal-webserverbind">bind</a>: 0.0.0.0
    <a href="#settingsinternal-webserverport">port</a>: 8080
<a href="#world-settings">world-settings</a>:
  <a href="#world-settingsdefault">default</a>:
    <a href="#world-settingsdefaultenabled">enabled</a>: false
    <a href="#world-settingsdefaultrender">render</a>:
      <a href="#world-settingsdefaultrenderrenderers">renderers</a>:
      - basic
      - biomes
      <a href="#world-settingsdefaultrenderrender-threads">render-threads</a>: -1
      <a href="#world-settingsdefaultrenderbiome-blend">biome-blend</a>: 2
      <a href="#world-settingsdefaultrenderskylight">skylight</a>: 5
      <a href="#world-settingsdefaultrendertranslucent-fluids">translucent-fluids</a>: true
      <a href="#world-settingsdefaultrendertranslucent-glass">translucent-glass</a>: true
      <a href="#world-settingsdefaultrenderheightmap-type">heightmap-type</a>: MODERN
      <a href="#world-settingsdefaultrenderbackground">background</a>:
        <a href="#world-settingsdefaultrenderbackgroundinterval">interval</a>: 5
        <a href="#world-settingsdefaultrenderbackgroundmax-chunks-per-interval">max-chunks-per-interval</a>: 1024
    <a href="#world-settingsdefaultui">ui</a>:
      <a href="#world-settingsdefaultuiblockinfo">blockinfo</a>: bottomleft
      <a href="#world-settingsdefaultuicoords">coords</a>: bottomcenter
      <a href="#world-settingsdefaultuilink">link</a>: bottomright
    <a href="#world-settingsdefaultzoom">zoom</a>:
      <a href="#world-settingsdefaultzoomdefault">default</a>: 0
      <a href="#world-settingsdefaultzoommax-out">max-out</a>: 3
      <a href="#world-settingsdefaultzoommax-in">max-in</a>: 2
    <a href="#world-settingsdefaultmarkers">markers</a>:
      <a href="#world-settingsdefaultmarkersupdate-interval">update-interval</a>: 5
    <a href="#world-settingsdefaultplayer-tracker">player-tracker</a>:
      <a href="#world-settingsdefaultplayer-trackerenabled">enabled</a>: true
      <a href="#world-settingsdefaultplayer-trackerinterval">interval</a>: 1
      <a href="#world-settingsdefaultplayer-trackercontrols">controls</a>:
        <a href="#world-settingsdefaultplayer-trackercontrolsshow">show</a>: true
        <a href="#world-settingsdefaultplayer-trackercontrolshidden">hidden</a>: false
      <a href="#world-settingsdefaultplayer-trackerlayer">layer</a>:
        <a href="#world-settingsdefaultplayer-trackerlayerpriority">priority</a>: 0
        <a href="#world-settingsdefaultplayer-trackerlayerz-index">z-index</a>: 999
      <a href="#world-settingsdefaultplayer-trackerhide-players">hide-players</a>:
        <a href="#world-settingsdefaultplayer-trackerhide-playersspectators">spectators</a>: true
        <a href="#world-settingsdefaultplayer-trackerhide-playersinvisible">invisible</a>: true
      <a href="#world-settingsdefaultplayer-trackernameplate">nameplate</a>:
        <a href="#world-settingsdefaultplayer-trackernameplateenabled>enabled</a>: true
        <a href="#world-settingsdefaultplayer-trackernameplateshow-head">show-head</a>: true
        <a href="#world-settingsdefaultplayer-trackernameplateshow-armor">show-armor</a>: true
        <a href="#world-settingsdefaultplayer-trackernameplateshow-health">show-health</a>: true
  <a href="#world-settingsworld">world</a>:
    <a href="#world-settingsworldenabled">enabled</a>: true
  <a href="#world-settingsworld_nether">world_nether</a>:
    <a href="#world-settingsworld_netherrender">render</a>:
      <a href="#world-settingsworld_netherrenderskylight">skylight</a>: 10
  <a href="#world-settingsworld_the_end">world_the_end</a>:
    <a href="#world-settingsworld_the_endrender">render</a>:
      <a href="#world-settingsworld_the_endrenderskylight">skylight</a>: 10
</pre>

## settings
This section holds all the plugin's global settings.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.debug-mode
**Default value**: `false`

When set to true, extra data will be printed to the console/logs.

Use this when trying to hunt down bugs.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.language-file
**Default value**: `lang-en.yml`

This selects the language file to use from the `locales/` directory.

Any entries in the selected file that do not exist will default to English.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory
Various settings for the web directory.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.path
**Default value**: `web`

This is the directory where all the plugin's website files are located.

This is a relative path, unless it starts with `/` in which case it will be absolute.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.read-only
**Default value**: `false`

When set to true, the plugin will not try to overwrite the contents of the `web` directory.

Use this when you make your own edits to the contents of the web directory. But be careful, updating the plugin may require updates to the contents, which will fail if this is set to true.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.tile-format
**Default value**: `png`

This controls the format of the tile images used in the map.

Valid options are: `png` or `webp`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver
Various settings for the internal web server

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.enabled
**Default value**: `true`

Whether or not the internal web server should run.

Disable this if you want to use an external server without being a reverse proxy (apache/nginx/etc).

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.bind
**Default value**: `0.0.0.0`

This is the IP of the interface you want the internal web server to bind to.

Note: This is **NOT** always the same as your public facing IP.

Warning: If you don't understand what this is, leave it set to `0.0.0.0`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.port
**Default value**: `8080`

This is the port the internal web server listens on.

Note: If you use a panel (like pterodactyl), make sure the port is allocated.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings
This section holds world specific settings.

Settings in the `default` section will apply to **all worlds**. This is where the majority of your settings will be set.

Add specific worlds to this section to override things in the default section for that world.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default
The default section. Settings here will be applied to **all worlds**

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.enabled
**Default value**: `false`

This controls if all worlds are enabled or not by default.

Set this to `false` if you have many worlds, but only want a few to be enabled using overrides.

Set this to `true` if you have a few worlds, or want the majority to be enabled and a few disabled using overrides.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render

This section holds settings about how to render your map.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.renderers
**Default value**: `[basic, biomes]`

Here is where you choose which renderer types to use. Each renderer creates a different type of map. There are 2 built in renderer types, `basic` and `biomes`.

The `basic` renderer will draw the highest layer of blocks of your world.

The `biomes` renderer will draw the biome at the highest block of your world.

Addons have the ability to add more renderer types to Pl3xMap, such as the Inhabited addon.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.render-threads
**Default value**: `-1`

This controls how many threads renders will use to render your map. By default, Pl3xMap will use 50% of your available CPU threads (value `-1`). On some weaker/overloaded server this may prove to be too much, so you have the ability to set a lower value here.

Warning: Do not set this too high, or you may lock up your server and cause it to crash. Pl3xMap _will_ use everything you allow it to use.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.biome-blend
**Default value**: `2`

<img align="right" src="https://i.imgur.com/b3GRbms.png">

This controls how much grass/foliage/water colors blend with each other at biome edges. This value is in number of blocks in an apothem around each block. Example, the default value of 2 will merge the colors in a 5x5 area.
<br clear="right">

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.skylight
**Default value**: `5`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.translucent-fluids
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.translucent-glass
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.heightmap-type
**Default value**: `MODERN`

This setting lets you choose what type of heightmap to render. There are 3 builtin types, `EVEN_ODD`, `MODERN`, and `OLD_SCHOOL`.

We have an example addon that adds a few more heightmap types, too. Examples of those can be seen on the [project's README](https://github.com/BillyGalbreath/Pl3xMap/blob/v2/examples/heightmaps/README.md).

Click on the screenshots for a larger view.

[<img align="right" src="https://i.imgur.com/bSLMSP6.png" width="200">](https://i.imgur.com/bSLMSP6.png)
`EVEN_ODD` will colors every other Y level a darker shade, similar to Dynmap's heightmap.
<br clear="right">

[<img align="right" src="https://i.imgur.com/MFilY2W.png" width="200">](https://i.imgur.com/MFilY2W.png)
`MODERN` is a clearer, more detailed view of the heightmap. It correctly shows vertical _and_ horizontal height differences, unlike v1 did.
<br clear="right">

[<img align="right" src="https://i.imgur.com/BLv0FDW.png" width="200">](https://i.imgur.com/BLv0FDW.png)
`OLD_SCHOOL` is the old heightmap type from v1. It doesn't correctly draw horizontal height differences, but we left it as an option because some people prefer it.
<br clear="right">

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.background

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.background.interval
**Default value**: `5`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.render.background.max-chunks-per-interval
**Default value**: `1024`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.ui

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.ui.blockinfo
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.ui.coords
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.ui.link
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.zoom

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.zoom.default
**Default value**: `0`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.zoom.max-out
**Default value**: `3`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.zoom.max-in
**Default value**: `2`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.markers

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.markers.update-interval
**Default value**: `5`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.enabled
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.interval
**Default value**: `1`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.controls

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.controls.show
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.controls.hidden
**Default value**: `false`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.layer

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.layer.priority
**Default value**: `0`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.layer.z-index
**Default value**: `999`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.hide-players

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.hide-players.spectators
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.hide-players.invisible
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.nameplate

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.nameplate.enabled
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.nameplate.show-head
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.nameplate.show-armor
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.default.player-tracker.nameplate.show-health
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world.enabled
**Default value**: `true`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_nether

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_nether.render:

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_nether.render.skylight
**Default value**: `10`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_the_end

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_the_end.render

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## world-settings.world_the_end.render.skylight
**Default value**: `10`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

