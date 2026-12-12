# SunEditor for Bludit

HTML Editor for formatting content. Dependency-free WYSIWYG alternative for the users who don't want to work with Markdown code.

## Install

From the Bludit admin panel: **Plugins → Add a plugin**, then look for it in
the plugins directory.

To install a specific version by hand, download `suneditor.zip` from the
[releases](../../releases) and unpack it into `bl-plugins/` so the files end up
in `bl-plugins/suneditor/`.

## Releasing

The version follows the bundled SunEditor, `3.2.6`. A change to the plugin alone
without a new SunEditor adds a suffix: `3.2.6-1`, `3.2.6-2`.

Bump `version` in `metadata.json`, then push a tag with the same version. The
release workflow builds `suneditor.zip` and attaches it:

```bash
git tag v3.2.6-1
git push origin v3.2.6-1
```

Then open a pull request in [bludit/plugins](https://github.com/bludit/plugins)
updating `version` and `download` in `plugins/suneditor.json`.

## Licence

The plugin is MIT. SunEditor itself is MIT, see <https://suneditor.com>.
