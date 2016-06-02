Test notebook
=============

- add more notebooks to
```bash
nglview/tests/js/test.js
```

- run

```bash
source devtools/travis-ci/clone_nbtest.sh
```

- run
```bash
jupyter notebook --port=8889 &
```

- run
```bash
# npm install -g nightwatch
nightwatch
```