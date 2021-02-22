REQUIREMENTS.TXT

python -m pip install -r requirements.txt 
python -m pip uninstall -r requirements.txt 


```
ansible>=2.4
molecule>=2.6
testinfra>=1.10
python-vagrant>=0.5.15
```

INSTALL



python -m pip install --user "molecule[docker,lint]"  
python -m pip install "molecule-vagrant"

INIT

```
molecule init scenario default --role-name db -d vagrant
```