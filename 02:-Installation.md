## TL;DR
PKevo does not require installation. Just get the code from the repository, install dependencies from `requirements.txt`. Make sure you got at least Python 3.8 on your system and have installed (or access) to [MØD](https://github.com/jakobandersen/mod) and [LigandScout](https://docs.inteligand.com/ligandscout/) (if you want to use the tool to its full potential).

## Installation Guide
ATM (version 0.3) this tool does not feature any fancy setup script, nor does it require an installation at all. In order to get it working, first make sure you're using Python 3.8 or higher. Then you can clone the repository and install the 3rd-party packages found in the `requirements.txt` file (e.g. install using pip: `pip install -r requirements.txt`). To confirm a correct setup, you can then try to execute the tool's help function via CLI by firstly navigating to the `/pkevo` folder inside the project's root directory and then running the command: `python pkevo.py -h`

## Additional Requirements
Besides the listed Python packages/libraries in the `requirements.txt`, you will also need to have installed (or at least be able to access) [MØD](https://github.com/jakobandersen/mod) and [LigandScout](https://docs.inteligand.com/ligandscout/), if you want to use the tool to its full potential. The paths to those tools must be set accordingly in `/pkevo/config/pkevo_config.py` (for more details see [Chapter 4. Settings and Parameters](https://github.com/p4tTt1/pkevo/wiki/04:-Settings#generalconfig)

**MØD** is an open-source software package responsible for transforming the rather abstract PKS Domain string into actual molecules (which are represented as graphs in MØD internally, but can be exported as canonical SMILES for further processing). These molecules are then used for the evaluation process, which is performed by **LigandScout**, a proprietary software tool, for which you need to obtain a license first.

Without **MØD** and **LigandScout** (which requires **MØD**), you can only use the `StringDistance` fitness function, which completely neglects the chemical aspect of the whole Polyketide generation process (hence it is mainly useful for understanding the overall workflow of PKevo.) For more details on available fitness functions and their usage, see section [4. Settings and Parameters](Settings). Without **LigandScout**, you can use the `StringDistance` and `FingerprintSimilarity` fitness functions. The latter allows PKS Domain strings to be transformed into actual molecules (represented as canonical SMILES strings). This usage would for example allow you to find a potential PKS for a given polyketide, for which you have the SMILES representation of the corresponding polyketide molecule.

## Test correct tool setup
There are several tests defined in`/pkevo/tests`, which you can run either individually with:

``` bash
cd pkevo/tests
pytest [NAME_OF_TEST_FILE.py]
```

or run all tests together with:
``` bash
cd pkevo/tests
pytest
```

**Note:** This requires you to have the `pytest` Python module installed (which you can install via `pip` for example)