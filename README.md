# pxutil

[![build-test-publish](https://github.com/peterjpxie/pxutil/actions/workflows/build_test_publish.yml/badge.svg)](https://github.com/peterjpxie/pxutil/actions)
[![black-code-style](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Some handy Python utilities

A sample to learn Python packaging

## Install
```
# install from pypi
pip install pxutil

# install from source in edit mode
cd <repo root>
pip install -e .
```

## Usage - CLI
```
px.chat -h      # chat cli based on X.AI and OpenAI APIs
px.onefile -h   # alternative to files-to-prompt, but hand crafted. See --tldr for examples.
px.token.counter -h # count LLM tokens of a give text file
px.runc -h      # compile and run single c file with gcc
px.ls.mod -h    # list content of a module/package: submodules, classes, functions.
px.loop -h      # run a command in loop
``` 

## Usage - Functions

See also docs/API.md for more details.
```
import pxutil as px

# run a command and capture stdout, stderr
r = px.bash('ls')
print(r.stdout)

# run a command like bash -x, not capture stdout, stderr
px.bashx('ls')

# shell alike grep
px.grep('ab','abc\ndef')

# normalize a path, by default no symlink resolution
px.normal_path('~/project/src/../README.rst')

px.trim_docstring('''
    ab
        cd
    ef
    '''
    )

# change work directory
with px.set_work_path("~") as p:
    os.listdir()

# import any module in a path
conf = px.import_any('~/config/config1.py')
print(conf.server_ip)

# exit program if return value is an exception
@px.exit_on_exception
def to_int(any):
    if isinstance(any, dict):
        return Exception('dict is not supported to convert to int.')
    return int(any)

# bespoke request, return decoded content or Exception if any error
# compatible with requests.request parameters
px.request()
NB: This logs requests and responses to files if log level is DEBUG, and log level and directory 
can be configured via environment variable PX_LOG_LEVEL (DEBUG) and PX_LOG_DIR.

# shorthand of px.request('POST',...)
px.post()

# set up loggers
px.setup_logger()

# read classic .env file w/o ini section headers, e.g. docker compose .env, and return a dict
# alternative to package dotnet
px.read_dotenv(file_path='.env')
```

## Usage - Agent skills
Just copy content of skills to your agent's skills folder, e.g., `~/.kimi-code/skills`.

- `deepseek-search` - search the live web and fetch pages as Markdown via DeepSeek's Search & Fetch APIs, when the answer needs current information or the contents of a specific URL.
- `office-docx` - create, read, edit, and validate Word documents (.docx).
- `office-pptx` - create, read, edit, and validate PowerPoint presentations (.pptx).
- `office-xlsx` - read, create, edit, and validate Excel workbooks, data, and formulas (.xlsx).
 

## Github Actions

The github action workflow has been configured to run build, test and publish to pypi with cibuildwheel which builds cython extension for multiple python versions and platforms.

The workflow is configured to run on PR, manually or when a release is created.

The publish job is executed only when a release is created.

## Test
```
git clone https://github.com/peterjpxie/pxutil.git
cd pxutil
pip3 install -r tests/requirements.txt

# current python version
pytest 

# or 
# multiple python versions
tox 

# or
# multiple python versions in docker
cibuildwheel --platform linux . 
```

Note some tests are not reliable, e.g. `test_post` depending on server https://httpbin.org, and moved to manual_test_xx.py to avoid CI failure. Please run them manually as follows.
```
pytest tests/manual_test_pxutil.py
``` 

## Places to Update Supported Python Versions
```
setup.py        # pypi description
tox.ini         # tox test
pyproject.toml  # cibuildwheel
```

## Build distributions ( Replaced with Actions / cibuildwheel for multiple python versions and platforms)

```
# build for current python version
pip install build
python -m build

# rm -rf dist/* && python setup.py sdist bdist_wheel    (deprecated)
```

## Build and Test - cibuildwheel locally for current platform

```
pip install cibuildwheel
# build with docker
cibuildwheel --platform linux . 
# cibuildwheel config in pyproject.toml
```

## Publish to pypi ( Replaced with Actions / cibuildwheel for multiple python versions and platforms)

```
twine upload dist/*
```

## docstring style and API doc generation
[Google style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) of docstring is used.

`pydoc-markdown` is used to generate API document based on docstring. `pydoc-markdown.yml` is the configuration file for filtering.

To generate doc:
```
pip install pydoc-markdown
pydoc-markdown
```