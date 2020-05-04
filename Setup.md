# MacOS

Install by brew

`brew search python`  
`brew install python@3.8`
 
Add to your PATH

`brew info python@3.8`  
`echo 'export PATH="/usr/local/opt/python@3.8/bin:$PATH"' >> ~/.zshrc`

Install virtualenv

`pip3.8 install virtualenv`  
`pip3.8 list`

Create virtual environment

`mkdir name && cd name`  
`python3.8 -m virtualenv venv`  
`source venv/bin/activate`  
`python --version`  
`deactivate`

Install package

`python -m pip install jupyter matplotlib numpy pandas scipy scikit-learn`

Requirements

`python -m pip freeze > requirements.txt`