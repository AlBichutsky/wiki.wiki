INSTALL

python -m pip install --user "molecule[docker,lint]"  
python -m pip install "molecule-vagrant"

INIT

```
molecule init scenario default --role-name db -d vagrant
```