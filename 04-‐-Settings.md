## TL;DR
If you don't really care or don't like the hassle, rest assured and simple have faith in the default parameters set in the config file and execute the tool without any additional options (by just running the command: `$ python pkevo.py`). **Note:** When playing around with different parameters and options, keep in mind that options provided as part of the the execution command might take precedence over parameters set in the config file (`/pkevo/config/pkevo_config.py`)!

## Options for tool execution in CLI
| Full name| Shorthand | Valid values | Description |
| ------ | ------ | ------ | ------ |
| --help | -h | / | Shows the help page and exists the app without execution |
| --verbose | -v | / | Use this flag to get additional output printed to the CLI |
| --start-ind | -si | / | This flag enables initialization of the GE with the individual defined in the config file |
| --no-files | -nf | / | Use this flag to disable file generation for storing results and other data |
| --fitness-function | -f |{`StringDistance`, `FingerprintSimilarity`, `PharmacophoreScore`}|Select the fitness function for GE simulation (default is `PharmacophoreScore`)|
|  --threshold | -t | `float value` | If set , the GE algorithm will stop once the defined fitness threshold is surpassed |
| --break-after | -b | `integer value` | If set, GE will stop if the overall best fitness has not improved for {x} GE iterations |

## Available parameters
All parameters that could be of interest for running different simulations, can be found in the file `pkevo/config/pkevo_config.py`. It is split into 3 different classes, in order to make things a bit more structured and the purpose of each parameter a bit more clearer. 

### EvolutionConfig
`EvolutionConfig` handles are parameters that influence how the Grammatical evolution behaves (the size of the generations, the number of generations, the selected fitness function, ...)
| Name| Description | Note |
| ------ | ------ | ------ |
| GRAMMAR_FILE_NAME | Defines which grammar file should be used |File must reside inside the /grammars folder. Generally speaking, there should be no need to change to a different grammar file |
| CODON_SIZE | Defined range limit for the value of each codon | Default of 127 should be fine for all purposes|
| GENOME_LENGTH | Sets the default length of an individual's genome | Using too short (<30 codons) genomes will lead to invalid individuals (those without a phenotype) more often. On the other hand, very long genomes with more than 100 codons can easily lead to very long and difficult to produce polyketides. |
| ELITE_SIZE | Defines how many of the best individuals of each generation will be considered for moving onto the next generation | Depending on how rugged or smooth the fitness landscape is, it might make sense to use anything between just 1-2 or up to 10-20% of generation size. How exactly (or if at all) this parameter is considered depends on the `REPLACEMENT_STRATEGY`. |
| POPULATION_SIZE | Determines the number of individuals (= size of the population) in the initial generation | Interesting parameter to play with. Depending on selected fitness function this can lead to a bit longer execution time of the simulation |
| GENERATION_SIZE | Number of individuals that will be retained in each generation after the evolutionary process | Interesting parameter to play with. Depending on selected fitness function this can lead to **quite** a bit longer execution time of the simulation |
| GENERATIONS | This determines the number of iterations in the evolutionary loop | Interesting parameter to play with, especially when you believe that the simulation has not yet converged towards an optimum. Greatly affects the execution time of the simulation. |
| MUTATION_PROBABILITY | The probability of a mutation occurring on each codon of the genome | |
| DELETION_PROBABILITY | The probability of a single codon being deleted from the genome | |
| INSERTION_PROBABILITY | The probability of a single codon being inserted into the genome | |
| CROSSOVER_PROBABILITY | The probability of crossovers occurring during offspring generation| |
| FITNESS_FUNCTION_OPTIMIZATION_MAP | Lists available fitness functions and their respective optimization type (either 'min' or 'max')| If not explicitly stated with the `-f` (or long form `--fitness`) option, the tool will use the first fitness function of this list. Editing this parameter therefore only makes sense if you want a different fitness function to be the default. Selected fitness function greatly affects the overall behaviour of the app and therefore also the runtime of a simulation |
| SELECTION_STRATEGY | Choose the selection strategy for selecting parent individuals | see `/grammatical_evolution/ge_utils/selection_strategies.py` for available options |
| REPLACEMENT_STRATEGY | Choose the replacement strategy for populations | see `/grammatical_evolution/ge_utils/replacement_strategies.py` for available options  |
| CROSSOVER_OPERATOR | Choose the crossover operation for offspring generation | see `/grammatical_evolution/ge_utils/crossovers.py` for available options  |
| WITHIN_CODING_REGION | If set True, crossover and mutations only occur in coding region of the genome | |
| VARIABLE_LENGTH | If set True, crossover points on two genomes may differ, leading to either growing or shrinking offspring genomes | |
| MULTIPROCESSING_CORES | Select the number of cores to be used for multiprocessing | Used in combination with **MØD** to increase performance of PKevo |

### SearchConfig
`SearchConfig` handles the 'start' and 'end' behaviour of the GE algorithm. You can define a potential starting individual for your simulations (**OPTIONAL** parameters), as well as define your ideal target object, towards which the GE algorithm will try to evolve (**REQUIRED** parameters).
| Name| Description | Note |
| ------ | ------ | ------ |
| STARTING_GENOME |A list of integers representing the genome of the starting individual, which can be included in the initial generation | STARTING_GENOME and STARTING_PHENOTYPE must both be provided and have used the same grammar previously, otherwise the starting individual cannot be initialized. Note: In order to actually use a starting individual, you have to explicitly use the `-si` (or long form `--start-ind`) option when executing the app |
| STARTING_PHENOTYPE | A string representing the phenotype (the PKS Domain string) corresponding to the genome of the starting individual | See notes for STARTING_GENOME |
| TARGET_SEQUENCE | if `StringDistance` is the selected fitness function, the GE algorithm will try to evolve towards this target sequence | |
| TARGET_SMILES | if `FingerprintSimilarity` is the selected fitness function, the GE algorithm will try to evolve towards this target molecule (which is represented as a SMILES string) | |
| TARGET_PHARMACOPHORE_FILE | if `PharmacophoreScore` is the selected fitness function, the GE algorithm will try to evolve a polyketide able to optimally dock onto the specified pharmacophore docking target | Specify only the file name (including the `.pmz` file ending). The file itself **must** reside inside `/chemistry/chemistry_mode/pharmacophores` |

### GeneralConfig
`GeneralConfig` holds all other parameters that are relevant for the application
| Name| Description | Note |
| ------ | ------ | ------ |
| LIGANDSCOUT_PATH | The absolute path to the executables for the LigandScout tools | A **must-change** parameter, since this will individual for every system, where you want to execute the app |
| MOD_PATH | The absolute path to the executables for MØD |  A **must-change** parameter, since this will individual for every system, where you want to execute the app  |
| GENERATE_PLOTS | If set True, the app will generate plots containing statistical measures for the created generations and individuals | |

