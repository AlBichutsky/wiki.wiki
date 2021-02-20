INSTALL

python3 -m pip install --user "molecule[docker,lint]"


INIT

```
molecule init scenario default --role-name db -d vagrant
```