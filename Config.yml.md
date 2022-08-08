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
</pre>

## settings
This section holds all the plugin's global settings.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.debug-mode
Default value: `false`

When set to true, extra data will be printed to the console/logs.

Use this when trying to hunt down bugs.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.language-file
Default value: `lang-en.yml`

This selects the language file to use from the `locales/` directory.

Any entries in the selected file that do not exist will default to English.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory
Various settings for the web directory.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.path
Default value: `web`

This is the directory where all the plugin's website files are located.

This is a relative path, unless it starts with `/` in which case it will be absolute.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.read-only
Default value: `false`

When set to true, the plugin will not try to overwrite the contents of the `web` directory.

Use this when you make your own edits to the contents of the web directory. But be careful, updating the plugin may require updates to the contents, which will fail if this is set to true.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.web-directory.tile-format
Default value: `png`

This controls the format of the tile images used in the map.

Valid options are: `png` or `webp`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver
Various settings for the internal web server

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.enabled
Default value: `true`

Whether or not the internal web server should run.

Disable this if you want to use an external server without being a reverse proxy (apache/nginx/etc).

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.bind
Default value: `0.0.0.0`

This is the IP of the interface you want the internal web server to bind to.

Note: This is **NOT** always the same as your public facing IP.

Warning: If you don't understand what this is, leave it set to `0.0.0.0`

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

## settings.internal-webserver.port
Default value: `8080`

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
Default value: `false`

This controls if all worlds are enabled or not by default.

Set this to `false` if you have many worlds, but only want a few to be enabled using overrides.

Set this to `true` if you have a few worlds, or want the majority to be enabled and a few disabled using overrides.

<div align="right"><sub><a href="#configyml">back to top</a></sub></div>

