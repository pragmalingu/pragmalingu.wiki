## How To Publish new Version
Bump version in setup.cfg and setup.py, \_\_init\_\_.py doku
```
python3 -m build
python3 -m twine upload dist/*

username: __token__
pw: See keepass
```
