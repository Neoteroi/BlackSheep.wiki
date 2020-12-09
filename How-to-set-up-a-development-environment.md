1. clone the repository
2. create a virtual environment
3. install requirements
4. first compilation, with: `make compile`
5. run tests: `pytest`

```bash
python -m venv env
source env/bin/activate
pip install -r requirements.txt

# first compilation
make compile

# run tests
pytest
```

--

# Testing a release in TEST environment of PyPi

```bash
pip install --index-url https://test.pypi.org/simple blacksheep \
            --extra-index-url https://pypi.org/simple
```