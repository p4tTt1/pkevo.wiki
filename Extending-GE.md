Since you have access to the complete source code of PKevo, you are of course free to make any changes in any part of the code to cater to your specific needs. Nonetheless, I wanted to make easier for others to change and enhance specific parts of the GE workflow, without having to search through the complete source code and make edits in multiple places.

For altering and extending the grammatical evolution process in PKevo, I therefore offer you the following options to make your life a bit more convenient.

## Grammar Rules
When it comes to the grammar you have two choices - either you may decide to adapt an existing grammar file (by altering an existing rule or adding a new rule), or you create a completely new [BNF](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form) grammar file. However you decide, you must ensure that the grammar file resides under `/pkevo/grammatical_evolution/grammars` and you must follow the following conventions:
1) Non-terminals are enclosed by `<` and `>`
2) Rule separator is `::=`
3) Choice separator for different production alternatives is `|` 

Note: There is no need to use quotes for string or integer terminals.

#### General advice
- whether you decide to edit an existing grammar or create your own grammar, is up to you. In any case, you will have to check if such actions will require you to also edit the (Sub-)strategies
- most often you will have to alter the grammar as a result of prior changes you made in the chemistry (for example by adding new reactions or molecules or strategies. You have to keep in mind that the grammar is static and does not automatically update itself in response to changes made in the available chemistry
- although the PKevo configuration allows you to easily swap out the used grammar file, you need to keep in mind that the (Sub-)strategy mapping must be able to handle such swaps, which is something you have to take care of. For that reason, it is suggested to work with slightly altered versions of a single grammar, instead of having completely different grammars with varying rule names etc. 

One possible use case of how you can benefit from this: You take the default grammar and create a copy of it into a new grammar file, where you alter the existing rules and for example remove certain starter molecules or whole rules like the Cyclization specification. You can then run your simulations and switch between the two grammar files and analyze the differences in your results.

## Fitness Functions
An integral part of evolutionary algorithms, fitness functions help you steer the direction in which you want the evolution of individuals to go and therefore help you define the problem that you are looking to solve with GE. PKevo was developed with the intention to use a pharmacophore docking score (which is provided by the external tool LigandScout, scoring function is called *Pharmacophore Fit*), however you are free to implement a custom fitness function using the provided template `FunctionTemplate`, which can be found under `/pkevo/grammatical_evolution/ge_utils/fitness_functions.py`.

The detailed instructions of how to write your own Fitness Function class is described in the aforementioned file and you are encouraged to use the already provided functions as inspiration. The main concerns to keep in mind are:
1) Ensure your class name is unique
2) Define all the required variables as explained in the template
3) Ensure you have a function called `objective_function`, which is the function that will be called by the GE algorithm (you can of course implement additional functions if you deem necessary
4) The GE algorithm will provide either a single individual or the whole generation (depending on the value of your `coevolution` variable and a dictionary, which you can use to store and look up already evaluated individuals in order to increase performance of your fitness function
5) It is important for you to define the `target` of your fitness function, for which you might have to extend the `SearchConfig` class inside the configuration file (`/pkevo/config/pkevo_config.py`)

Once your new fitness function class has been defined, you can already use it by executing PKevo and providing your new fitness function classname as an argument like this:
```bash
python pkevo.py -f [YOUR-CUSTOM-FITNESS-CLASS]
```

## Selection Strategies
Selection strategies are used to select potential parent individuals for the upcoming offspring creation (which in turn is performed by the crossover operator).

Similar to writing custom fitness functions, you can also add new selection strategies by extending the `selection_strategies.py` file (located under `/pkevo/grammatical_evolution/ge_utils`). Since selection strategies tend to be less complex than fitness functions, you do not define a whole new class, but instead you only write your new function inside the file. 

You can choose any name for your function, but it has to take a list of individuals as its first argument and it must return a list of individuals. You can define additional arguments if you want to further alter the behaviour of your function, but these arguments must then be set and provided by the `pkevo_config.py` file.

In order to be able to use your new selection strategy, you have to edit the `SELECTION_STRATEGY` variable in the `pkevo_config.py` file and set it to the name of your new function. Once this is done, you can run a new simulation with PKevo and the GE algorithm will use your new custom selection strategy. **Note:** Unlike fitness functions, selection strategies as set only via the corresponding variables inside the configuration file.

## Replacement Strategies
A replacement strategy defines how a new generation is chosen from the available individuals.

Analogue to selection strategies, you may also add additional replacement strategies in a very similar way. For that, you will have to edit the `replacement_strategies.py` file (again located under `/pkevo/grammatical_evolution/ge_utils`). It will have to take two arguments (both will be lists of individuals), the first argument is the "new population", which was generated in the current step of the evolutionary loop (it contains the offspring), and the second argument is the "old population", so the individuals of the previous generation.
 
**Your function should return a sorted list of individuals**, which will make up the new generation. Sorting should be done based on the fitness values of the individuals from best to worst and you are strongly encouraged to use the `.sort(reverse=True)` function on your list, which will call the overridden `__lt__()` function from `_Individual`, which automatically takes into account the optimization type of the used fitness function (and hence whether it needs to sort from high values to low values or vice versa).

To use your new selection strategy, you have to edit the `REPLACEMENT_STRATEGY` variable in the `pkevo_config.py` file and set it to the name of your new function.

## Crossover Operators
The crossover operation tells the GE algorithm how offspring individuals shall be created. PKevo currently implements two type of crossover operations - one-point and two-point crossover.

Just like for selection and replacement strategies, you will have write your custom crossover operator as a new function inside `/pkevo/grammatical_evolution/ge_utils/crossovers.py`. The GE algorithm will provide the first and the second parent individual, the default fitness value (as defined in the selected fitness function) and two additional arguments, `within_used` and `variable_len`, which you may or may not decide to use (what these two arguments represent is described inside the file and also in the configuration file, where these two parameters originate from). From this also stems the first limitation - you can only implement crossover functions, which use at most two parents. Multi-parental crossover functions are currently not supported by PKevo and would require you to first adapt the GE algorithm, which is certainly possible but outside the scope of this Wiki.

Set the `CROSSOVER_OPERATOR` to the name of your new function, so that the GE algorithm will use it for the next simulation.

**Note:** The already implemented crossover functions return two individuals as offspring to prevent any parts of the genomes "to be lost", however you can return an arbitrary amount of offspring (again as a list), since the GE algorithm will automatically repeat the offspring creation until it collected enough individuals to fill a generation.