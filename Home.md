## PKevo - Polyketide Evolution

Solving the Polyketide Design problem using Grammatical Evolution. A Master thesis project by Patrick Kaleta, based on previous work done by **Robert Haas**. Supervised by **Prof. Christoph Flamm**.

## The PKevo Workflow
![PKevo workflow drawio](https://github.com/user-attachments/assets/fd7bc100-0415-4be7-b538-30777ae4bd11)

PKevo utilizes an evolutionary algorithm (Grammatical Evolution) to generate polyketide synthases. These are responsible for synthesizing polyketides, which is done through chemical modelling using the tool [MØD](https://github.com/jakobandersen/mod). The constructed polyketide molecules are then evaluated through virtual screening (done by [LigandScout](https://docs.inteligand.com/ligandscout/)), in which they are docked to a pharmacophore and scored based on the binding capabilities. With these scores the next round of PKS generation is influenced and the whole process is repeated several times, leading to better and better results over time.

See the other chapters to dive deeper into the processes and logic behind PKevo.




Last updated on 15.9.2024