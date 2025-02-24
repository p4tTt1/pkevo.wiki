## TL;DR
If you rather prefer to dig into the code itself instead of reading through a Wiki, your two starting points will be `/pkevo/grammatical_evolution/grammatical_evolution.py` and `/pkevo/chemistry/chemistry.py`. The various test cases inside the `/pkevo/tests` folder might also help you to get a first understanding of how PKevo works.

## General PKevo Workflow in the Code
![Software_architecture-drawio](https://github.com/user-attachments/assets/269f96b3-e280-48e8-a34a-91dffa2a777d)
The behavior of the tool is controlled by the configuration file `/pkeveo/config/pkevo_config.py`. ALl available parameters in the configuration are explained in this Wiki. When PKevo is executed, the config file is read and the selected parameters are loaded by the application, which in turn means that the respective strategies for selection and replacent, the operations for crossover, the probability of mutations, etc. is determined by the configured values in the config file. The GE algorithm inside `/pkevo/grammatical_evolution/grammatical_evolution.py` is then executed. Each individual should get a genotype (consisting of an array of integers) and a phenotype (string representation of a PKS, listing the domains and used molecules) 

When it comes to the evaluation of the individuals (given that Pharmacophore Fitness function is selected), the individuals' phenotypes are translated using MØD inside the `/pkevo/chemistry/chemistry.py`, `/pkevo/chemistry/pk_strategy_generator.py` and `/pkevo/chemistry/substrategy_generator.py` scripts. As a result each individual should now have one or several molecules represented as SMILES strings, which are the products of the corresponding PKS of that individual.

Lastly, `/pkevo/external_tools/ligand_scout_singleton.py` is responsible for triggering LigandScout to perform the virtual screening against the selected pharmacophore. As a result each individual should get a score for each of its molecules.

The GE algorithm then analyses and compares each individual based on the received scores and given the selected parameters from the config file then starts to perform the next iteration of the GE algorithm.

## Running Tests
Make sure you have [pytest](pytest.org) installed (install it using `pip install pytest` if necessary) and run `pytest` or `pytest --no-summary -s` while inside the app root directory or the `/tests` directory. Alternatively, you can also run specific test cases only with `pytest [NAME-OF-TEST-SCRIPT.py]`. Some tests can take quite some time to finish (e.g. fitness functions, which rely on external tools). To skip those tests, you can run `pytest -m "not long_running"`.

Certain test cases will require external tools to be available (e.g. MØD is required to test the functionality of the chemistry, `test_chemistry.py`and LigandScout is needed for testing the Pharmacophore fitness function in `test_pharmacophore_fitness.py`). Other test cases primarily focus on validating the functionality of the grammatical evolution and its indidividual components. If you wish to add new functions or strategies for evaluating fitness, selecting offspring etc., it is recommended to also adapt or add new test cases to ensure proper execution of PKevo.

## Logging
Several loggers have been implemented, which help keep track of what is happening during a GE simulation. All logs can be found inside the `/logs` folder. Logs don't get deleted after a simulation, so over time these files can grow in size. It is advised to delete the logs regularly, unless unexpected issues are occuring.  