Create your awesome GeoKey extensions! Follow these simple steps:

To start, fork or [download archived version](https://github.com/ExCiteS/geokey-extension-boilerplate/archive/master.zip) of this repository. We give you all rights to modify and change the code, basically do whatever you want!

Rename all occurences of `geokey_extension` and `geokey-extension` with the name of your Python package (e.g. `geokey_awesome_extension`):

- `setup.py`
- `MANIFEST.in`
- `.travis.yml`
- `geokey_extension/__init__.py`
- `travis/settings/settings.py`

Don't forget to rename the directories accordingly. Also, edit `README.rst` - Travis CI and Coveralls badges should have URL of your GitHub repository, also your repository should be enabled on those services.

Edit LICENSE file and change the copyright holder name. If you plan to change the license itself, change it in `setup.py` also.

Follow the README instructions on how to set up and install the extension.

When you finish and have a stable release, change the version in `geokey_extension/__init__.py` (follow [semantic versioning](http://semver.org)).
