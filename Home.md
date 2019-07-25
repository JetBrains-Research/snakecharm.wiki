# About

# Installation

See [README.md](https://github.com/JetBrains-Research/snakecharm/blob/master/README.md)

# Setup Snakemake support

To enable all code insight features (e.g. code completion for `directory`, `touch`, etc methods) please configure Python SDK with installed snakemake package.

**In PyCharm:**
* PyCharm | Preferences | Project: <name> | Project Interpreter
  <img>
* Press `gear` icon and choose 'Add..'
* Select Python Interpreter, e.g. `Conda Environment | Existing environment | Interpreter: some conda env with snakemake package installed`. Press OK.
  <img>
* Ensure that project interpreter is set. Press OK. 
  <img>
**Expected Result:**

Code completion works for Snakemake specific methods and usages of these methods not highlighted with `Unresolved reference` error.

<img>