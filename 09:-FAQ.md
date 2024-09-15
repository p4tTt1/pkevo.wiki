# 1. General Questions
## Q: Who is PKevo intended for?
**A:** PKevo was developed for other researchers and people with a general interest in evolutionary algorithms or polyketide design. While PKevo is not limited to experts, it's advisable to have some background in programming and chemistry for effective use.

## Q: Can I extend PKevo with my own features or algorithms?
**A:** Absolutely! PKevo was designed with flexibility and extensibility in mind. The modular architecture allows you to add various features yourself. Refer to [Chapter 5 - Extending PKevo](https://github.com/p4tTt1/pkevo/wiki/05:-Extending-PKevo) for guidance.

## Q: Why can't I find PKevo on the official Python Package repository (PyPI)?
**A:** PKevo was developed as part of a Master's thesis project, and while it's been an important aspect of mine to design the app for extensibility and robustness, I cannot guarantee active development and maintenance beyond this project's scope. It is for those reasons of an uncertain future that I believe it would be irresponsible to host this application on PyPI. However, you can still access the source code from this Git repository and use it for your research purposes.

## Q: How reliable are the results I get from PKevo?
**A:** PKevo is a functioning "proof of concept" prototype, demonstrating that evolutionary algorithms can assist researchers in finding and designing polyketides with specific characteristics. It's essential to note that **evolutionary algorithms**, as a type of search heuristics, **do not guarantee the generation of the optimal result**. Furthermore, the generated polyketides depend significantly on the used grammar and chemistry, which may not be entirely complete or correct in the context of PKevo. This is why PKevo is designed for easy adaptation of the grammar and chemistry components, allowing you to customize them to your specific needs.

# 2. Questions regarding PKevo simulations
## Q: What are some common use-cases where PKevo can help me?
**A:** The primary use-case is where you're trying to find a polyketide that is able to dock to a certain receptor. You provide PKevo with the necessary pharmacophore and you run a simulation using the `PharmacophoreScore` fitness function. PKevo will try to find you the best polyketide and provide you with its polyketide synthase (PKS) and the resulting molecule (as a canonical SMILES string), which scored best according to _LigandScout_.

A second use-case would be were you already have your polyketide (and know its molecule), but you are interested in alternative PKSs that can produce similar molecules. Here you could try leverage PKevo's `FingerprintSimilarity` fitness functions (this requires significantly less time than `PharmacophoreScore`), which will let PKevo generate you polyketides that have a high molecular fingerprint similarity to the given molecule.

## Q: I'm disappointed with the results of my simulation. What can I do differently?
**A:** There can be various reasons and it strongly depends on the selected fitness evaluation function you're using. It can take PKevo a couple of iterations before it finally generates individuals that get fitter and fitter over time. Hence, it is essential that you ensure that the simulation runs enough iterations in order the generate many generations of individuals. You may also want to increase the initial population size for the starting generation and you might also want to try to increase probabilities for different mutations (more on the available parameters for you to configure in [Chapter 4 - Settings and Parameters](https://github.com/p4tTt1/pkevo/wiki/04:-Settings)).