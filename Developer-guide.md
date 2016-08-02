Test notebook
=============

- add more notebooks to
```bash
nglview/tests/js/test.js
```

- run

```bash
source devtools/travis-ci/clone_nbtest.sh
jupyter notebook --port=8889 &

# if only want to run several basic notebooks, uncomment below
# python ./devtools/make_test_js.py --basic

# npm install -g nightwatch
nightwatch
```

Developer mode
===============
```bash
python setup.py build --npm
pip install -e .
```
Tips
====

- Use Google Chrome with `incognito` mode to avoid cache.

- If you don't see the effect from your change with js files, might need to clear the web-browser cache.