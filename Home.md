Welcome to the nglview wiki!

# Make change and test

- pip install -e . # develop mode

# Install `pytraj` (info for Alex)

- If you got any trouble, just delete all installed folders (pytraj, libcpptraj.so)

- Find libcpptraj.so directory

```bash
locate libcpptraj.so
```
- Install `pytraj`
```bash
git clone https://github.com/Amber-MD/pytraj
cd pytraj
python setup.py install
```