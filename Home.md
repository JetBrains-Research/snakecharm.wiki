# About

**SnakeCharm** is a plugin for [PyCharm](https://www.jetbrains.com/pycharm/) / [IntelliJ Platform IDEs](https://www.jetbrains.com/products.html?fromMenu#type=ide) which adds support for [Snakemake](https://snakemake.readthedocs.io/en/stable/) workflows language

# Installation

See [README.md](https://github.com/JetBrains-Research/snakecharm/blob/master/README.md)

# Setup Snakemake support

To enable all code insight features (e.g. code completion for `directory`, `touch` etc methods) please configure Python SDK with installed snakemake package. 

Otherwise not all smart code insight features will be enabled and you could see errors like `Unresolved reference` for all snakemake specific methods.

### In PyCharm:
* Open `PyCharm | Preferences | Project: <name> | Project Interpreter`

  ![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/proj_interp_settings.png)

* Press `gear` icon and choose 'Add..'
* Select Python Interpreter, e.g. `Conda Environment | Existing environment | Interpreter: some conda env with snakemake package installed`. Press OK.

  ![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/proj_interp_add.png)

* Ensure that project interpreter is set. Press OK. 

  ![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/proj_interp_configured.png)

* Wait until indexing and updating python library skeletons has finished

  ![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/proj_interp_updating_indexes.png)
  
### Example: Snakemake support is configured:

Code completion works for Snakemake specific methods and usages of these methods not highlighted with `Unresolved reference` error.

![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/expected_result.png)

### Example: Interpreter with snakemake not configured:

In this case not all smart code insight features are enabled and you could see errors like `Unresolved reference` for all snakemake specific methods.

  ![alt text](https://github.com/JetBrains-Research/snakecharm/wiki/images/setup_support/proj_interp_no_snakemake.png)