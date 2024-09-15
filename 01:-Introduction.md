 ## 1. Project Background
Solving the Polyketide Design problem using Grammatical Evolution. A Master thesis project by Patrick Kaleta, based on previous work done by Robert Haas. Supervised by Prof. Christoph Flamm.

## 2. Project Goals
PKevo (an application written in Python) implements an evolutionary algorithm (namely Grammatical Evolution, short GE) with the goal of finding suitable polyketides that would be capable of binding to a chosen pharmacophore docking target. For that purpose it utilizes the tools [MØD](https://github.com/jakobandersen/mod) and [LigandScout](https://docs.inteligand.com/ligandscout/).

**Note:** 
Due to resource and time restrictions, PKevo does not strive to be a fixed and inflexible "done-deal". It was implemented with the possibility in mind, for others to easily extend its current capabilities.  

## 3. About Polyketides
Polyketides are a very diverse class of natural compounds of immense pharmacological interest. They are commonly biosynthesized through a large modular protein complex called a polyketide synthase (PKS). You can imagine a PKS as sort of an assembly line in a factory, where a polyketide is passed from station to station and iteratively altered and expanded and finally released as a finished polyketide. Theses 'stations' are commonly referred to as _Domains_ (each fulfilling a specific role in the polyketide generation), which in turn are groupt into _Modules_. This concept of how a polyketide is iteratively created by these individuals building blocks is a key feature that PKevo exploits for its evolutionary algorithm.

## 4. About Grammatical Evolution
Evolutionary algorithms (EA) are a generic population-based metaheuristic optimization algorithm inspired by biological evolution [[Wikipedia](https://en.wikipedia.org/wiki/Evolutionary_algorithm)].

In Grammatical Evolution (GE), which is a form of EA, a grammar is responsible for mapping a genome (which is usually represented as an array of numbers) to a phenotype (the expressed characteristic of an individual, that serves as a basis for its fitness evaluation). This grammar has to be problem-specific, meaning it will depend on the problem that the GE should try to find an optimal solution for. Besides the grammar, there are other important components and concepts in GE, which are also shared by other types of evolutionary algorithms, like:
- **Selection/Replacement:** The _Selection_ step takes care of selecting individuals that will take part in creating the next generation of individuals
- **Crossover:** This step takes selected parent individuals and creates offspring for the new generation by performing crossover operations on the parental genomes
- **Mutation:** This step further alters the genomes of the offspring individuals
- **Evaluation:** A key task of EA is to evaluate individuals. This is done by a fitness function, which (like the grammar) is defined based on the specific problem at hand.


## 5. About the Application Structure and Philosophy behind PKevo
### Packages and significant files
PKevo is structured into several packages, with `grammatical_evolution` and `chemistry` being the two main packages, responsible for running the GE algorithm and providing the necessary chemistry (reactions and molecules) for polyketide generation. The `config` package contains scripts and modules needed for setting up and monitoring the environment for running simulations successfully. Of special interest to you will be `/pkevo/config/pkevo_config.py`, which is where you can set various parameters for fine-tuning and altering the behaviour of PKevo.

`pkevo.py` (located under `/pkevo`) serves as the entry point to start the application via the CLI. You can provide optional arguments when executing this file. For a full list of options see [Chapter 3 - Running PKevo](https://github.com/p4tTt1/pkevo/wiki/03:-Execution).

The results of your simulations will be stored (unless explicitly deactivated by the user) under the `/simulation_results` folder.

### Modularity and Flexibility
Pioneering work on this project was started by Robert Haas back in 2017 (possibly even 2016),however it was not finished and remained hanging in the balance for a while, until it was again picked up and re-started by myself. 

Thanks to the invaluable insight this allowed me to gain right from the beginning, I made it an important goal of myself to strive for an application that would not try to solve it all, but rather something that will serve as a functioning, stable basis for future endeavors into the field of designing polyketides. This meant I would have to create something that could be easily extended and maintained in the future. Hence it became an important goal to create a structured and well-documented software application, capable of demonstrating the effectiveness of using an evolutionary algorithm for the polyketide design problem, while refraining from implementing too many flashy, nice-to-have features, which could jeopardize the overall success of this Master's thesis project (following principles like [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) and [KISS](https://en.wikipedia.org/wiki/KISS_principle)). 