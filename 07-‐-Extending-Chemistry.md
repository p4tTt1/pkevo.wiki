If you have previously read through the source code or any other informational material provided by me, you will have probably noticed that I'm not coming from a strong chemical background, hence a rather lacking  thorough description of the involved chemical aspects in both code and documentation. Despite that, or rather even because of that, I made significant efforts to ensure that you are free to adapt and enhance the chemistry involved in PKevo.

While the GE algorithm is responsible for generating new individuals over and over again, it cannot create the respective molecules of a generated polyketide synthase. And neither can in fact any other part of PKevo create those molecules, which is the reason for why [MØD](https://github.com/jakobandersen/mod) was integrated into PKevo. MØD is a tool capable of modelling chemical systems using graphs and graph transformation rules. MØD allows us to specify to which molecules and reactions we want to limit our "Polyketide chemical space" and how these molecules and reactions can interact. (For more on MØD, see this [paper](https://link.springer.com/chapter/10.1007/978-3-319-40530-8_5).)

## A word of precaution
While for the GE algorithm it is quite simple to separate certain tasks from one another (meaning you won't have to worry about selection and replacement operations, when all you did was adding a new crossover implementation), changing a part of the chemistry will often mean further necessary adjustments in other aspects of the chemical setup (in some cases it will even mean that you will have to adjust the grammar file). So, keep that in mind when you plan to alter the chemistry used in PKevo.

## Molecules
All molecules that are available inside the `/pkevo/chemistry/chemistry_model/molecules` are loaded at the very beginning of a PKevo simulation and remain unchanged for the duration of the simulation. Molecules are split into three categories:
1) **Basic molecules** - These can be molecules like water carbon dioxide and can take part in the reactions, but they are not the building blocks from which a polyketide is later created
2) **Starter molecules** - These are the molecules that are available for the loading module of the PKS
3) **Extender molecules** - These are the molecules that are available for all the other remaining modules of the PKS, which extend the polyketide molecule

You can add a new molecule, by creating a new `.smi` file inside one of the three subfolders located under `/pkevo/chemistry/chemistry_model/molecules`. Inside that file should only be the corresponding SMILES representation of the molecule you want to add. The file name should be the name of the molecule and will be later used by PKevo to identify to molecule internally.

If you want the GE algorithm to consider your new molecule for the PKS Domain-string creation, you will also have to update the corresponding grammar production rule in the grammar file (located under `/pkevo/grammatical_evolution/grammars` and add the name of your molecule (Note: mind upper and lower cases!) on the right-hand side of the rule.

**Note:** Each molecule object from a molecule file is a `Graph` type object from MØD ([Link](https://jakobandersen.github.io/mod/pymod/graph/Graph.html#mod.Graph))

## Reaction
Reactions are handled in a similar way as molecules and all available reactions are located next to the molecules folder inside `/pkevo/chemistry/chemistry_model/reactions`. To keep things manageable, reactions can be further categorized by placing them in any of the existing sub-folders (you may even create your own sub-folder inside `/reactions`, though do not create sub-folders inside sub-folders!). Each reaction needs to be place inside a dedicated `.gml` file (for more on the GML format see this [Wikipedia entry](https://en.wikipedia.org/wiki/Graph_Modelling_Language)). Just like with molecules, the file name will be used by PKevo internally to further handle the reaction.

To put any reaction to actual use, you will have to include them in a (Sub-)strategy.

**Note:** Each reaction object from a reaction file is a `Rule` type object from MØD ([Link](https://jakobandersen.github.io/mod/pymod/rule/Rule.html#mod.Rule))

## (Sub-)strategies
Strategies are defined by MØD and used to build and manipulate the graph objects. There are different types of strategies available, so please refer to the [official documentation](https://jakobandersen.github.io/mod/dgStrat/index.html#dgstrat) for MØD for all the specific details. 

Neither MØD nor PKevo clearly differentiate between strategies and sub-strategies (in MØD there are simply just `Strategy` objects), but in PKevo the term `sub-strategy` is used to describe a specific part of the overall `strategy` that is ultimately used to generate molecules out of a given PKS Domain-string. `Sub-strategies` are (like molecules and reactions) generated/loaded once during the initial setup of a PKevo simulation and remain unchanged and are building blocks for `strategies`. A `strategy` is generated dynamically for each PKS Domain-string individually. (Note: One PKS Domain-string will always lead to the same one strategy and hence the same molecules will be released as products for a given PKS Domain-string every time.)

You can have a look at how PKevo generates sub-strategies (`/pkevo/chemistry/substrategy_generator.py`) and strategies (`/pkevo/chemistry/pk_strategy_generator.py`), however your own substrategies should be placed inside `/pkevo/chemistry/chemistry_model/substrategies` into the file `user_strategies.py`. The intention behind that is to clearly separate pre-defined sub-strategies from user-defined sub-strategies.

For you to add a new sub-strategy, you need to do two things inside `user_strategies.py`:
1) Write your `sub-strategy` as a function. This function will (just like the pre-defined sub-strategy functions) take the already existing, but not yet finished, `strategy` which you can now extend as you wish (for example by adding a new reaction you previously defined) and return the altered `strategy` object. **Note:** To provide you with the same functionality `pk_strategy_generator.py` has to offer for its pre-defined sub-strategies, an instance of the class `PKStrategyGenerator` is passed along to your custom function as a second argument.
2) After you defined your new function, you must map it to an existing grammar rule by editing the `extended_rule_to_strat_mapping` dictionary object inside `user_strategies.py`. **Note:** If you don't do that, your custom function is not assigned to any part of the PKS Domain-string and will therefore never be called.

### Important Note
The way the mapping is currently implemented allows you to overwrite already existing 'grammar rule' -> 'sub-strategy' mappings. Meaning, if you add a mapping for the grammar rule `<XY>` to the `extended_rule_to_strat_mapping` dictionary, this mapping will take precedence over an already pre-defined mapping for that same rule. This basically allows you to overwrite existing sub-strategies that you're not satisfied with, without having you to alter the existing code directly.