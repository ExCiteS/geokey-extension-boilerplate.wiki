Create your awesome GeoKey extensions! Follow these simple steps:

To start, fork (you will need to rename later) or [download archived version](https://github.com/ExCiteS/geokey-extension-boilerplate/archive/master.zip) of this repository. We give you all rights to modify and change the code, basically do whatever you want!

Rename all occurences of `geokey_extension` and `geokey-extension` with the name of your Python package (e.g. `geokey_awesome_extension` and `geokey-awesome-extension`) in these files:

- `setup.py`
- `MANIFEST.in`
- `.travis.yml`
- `geokey_extension/__init__.py`
- `geokey_extension/tests/test_urls.py`
- `travis/settings/settings.py`

Don't forget to rename the directories accordingly. Also, modify `geokey_extension/urls.py` and `geokey_extension/tests/test_urls.py` with your URL path, edit `README.rst` - Travis CI and Coveralls badges should have URL of your GitHub repository (your repository should be enabled on those services).

Edit LICENSE file and change the copyright holder name. If you plan to change the license itself, change it in `setup.py` also.

Follow the README instructions on how to set up and install the extension.

If you don't need admin pages for your extension, you can disable that in the `geokey_extension/__init__.py`:

```
display_admin=False
```

`templates` directory won't be needed anymore, so you can remove it, also removing inclusion from `MANIFEST.in`.

You can also restrict the extension to only superusers of the system to be able to access the extension specific admin pages of your extension. Just set:

```
superuser=True
```

When you finish and have a stable release, change the version in `geokey_extension/__init__.py` (follow [semantic versioning](http://semver.org)).