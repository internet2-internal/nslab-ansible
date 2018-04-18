Suggest you use Python3 virtualenv
```
python3 -m venv .
source bin/activate
```

Update pip and install requirements
```
pip install --upgrade pip
pip install -r requirements.txt
```

Install napalm-ansible (currently need to install from source, issues when using pip)
```
git clone https://github.com/napalm-automation/napalm-ansible.git
cd napalm-ansible
python setup.py install
```

