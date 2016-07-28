- uninstall old nglview
```bash
conda remove nglview

# or
pip uninstall nglview

# then delete 
$HOME/.local/share/jupyter/nbextensions/nglview # linux
$HOME/Library/local/share/jupyter/nbextension/nglview # osx

# then install new nglview
```

If nothing works, try
```bash
pip install ipywidgets
jupyter nbextension enable --py widgetsnbextension --user
python -m ipykernel install --user
```