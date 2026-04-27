Genetic algorithms operate on a set of possible solutions. Because of the random nature of genetic algorithms, solutions found by an algorithm can be good, poor, or infeasible \[defective, erroneous\], so there should be a way to specify how good that solution is. This is done by assigning a fitness value \[or just fitness\] to the solution. Chromosomes represent solutions within the genetic algorithm. The two basic components of chromosomes are the coded solution and its fitness value.

Chromosomes are grouped into population \[set of solutions\] on which the genetic algorithm operates. In each step \[generation\], the genetic algorithm selects chromosomes from a population \[selection is usually based on the fitness value of the chromosome\] and combines them to produce new chromosomes \[offsprings\]. These offspring chromosomes form a new population \[or replace some of the chromosomes in the existing population\] in the hope that the new population will be better than the previous ones. Populations keep track of the worst and the best chromosomes, and stores additional statistical information which can be used by the genetic algorithm to determine the stop criteria.

A chromosome, in some way, stores the solution which it represents. This is called the representation \[encoding\] of the solution. There are a number of probable ways to represent a solution in such a way that it is suitable for the genetic algorithm \[binary, real number, vector of real number, permutations, and so on\] and they mostly depend on the nature of the problem.

<img width="460" height="517" alt="image" src="https://github.com/user-attachments/assets/e909f972-0ecd-46df-9993-eb669b53a2ea" />

Diagram - Chromosome representations \[for maximization of a single-parameter function\]

<img width="293" height="353" alt="image" src="https://github.com/user-attachments/assets/cf3d91fd-1473-4bf1-aa1a-919924faaddf" />

Diagram - Chromosome representations \[Traveling Salesman Problem\]

Genetic algorithms produce new chromosomes \[solutions\] by combining existing chromosomes. This operation is called crossover. A crossover operation takes parts of solution encodings from two existing chromosomes \[parents\] and combines them into a single solution \[new chromosome\]. This operation depends on the chromosome representation, and can be very complicated. Although general crossover operations are easy to implement, building specialized crossover operations for specific problems can greatly improve the performance of the genetic algorithm.

<img width="431" height="630" alt="image" src="https://github.com/user-attachments/assets/9c457b77-698e-4c17-b0e7-582ec1014684" />

Diagram - Crossover operation examples

Before a genetic algorithm finishes the production of a new chromosome, after it performs a crossover operation, it performs a mutation operation. A mutation operation makes random, but small, changes to an encoded solution. This prevents the falling of all solutions into a local optimum and extends the search space of the algorithm. Mutations as well as crossover operations depend on the chosen representation.

<img width="431" height="395" alt="image" src="https://github.com/user-attachments/assets/88985e02-4b30-4102-967a-f7a408599911" />

Diagram - Mutation operation examples \[swap mutation is performed over the first, and over the second, an invert mutation is performed\]

Crossover and mutation operations are not always performed when producing a new chromosome. If crossover is not performed, the genetic algorithm produces a new chromosome by copying one of the parents. The rates of crossover and mutation operations are called crossover probability and mutation probability, respectively. The crossover probability is usually high \[about 80%\], and the mutation probability should be relatively low \[about 3%, but for some problems, a higher probability gives better results\]. A higher mutation probability can turn the genetic algorithm in to a random search algorithm.

The last operations defined by genetic algorithms used to manipulate chromosomes are fitness operations and fitness comparators. A fitness operation measures the quality of the produced solution \[chromosome\]. This operation is specific to the problem, and it actually tells the genetic algorithm what to optimize. Fitness comparators \[as their name suggests\] are used to compare chromosomes based on their fitness. Basically, a fitness comparator tells the genetic algorithm whether it should minimize or maximize the fitness values of chromosomes.

Choosing parents for the production of new chromosomes from a population is called selection. Selection can be based on many different criteria, but it is usually based on the fitness value. The idea behind this is to select the best chromosomes from the parents in the hope that combining them will produce better offspring chromosomes. But, selecting only the best chromosomes has one major disadvantage, all chromosomes in a population will start to look the same very quickly. This narrows the exploration space, pushes the genetic algorithm into the local optimum, and prevents the genetic algorithm from finding possibly better solutions that reside in inaccessible areas of the exploration space. To preserve the diversity of chromosomes \[and a wider exploration space\] within the population, selection operations usually introduce a factor of randomness in the selection process. Some implementations of selection operations are entirely random.

One problem may occur with selection operations that are based on fitness values. When there is a chromosome with a dominant fitness value, it will be selected most of the times, thus it will cause problems similar to the existing ones. To prevent this, fitness values can be scaled \[transformed\] to lower the difference between dominant chromosome(s) and the rest of the population \[this allows other chromosomes to be selected\]. There are many ways to transform a fitness value. Usually, they are implemented by applying a mathematical transformation to the fitness value, but there are other methods like ranking based scaling that use the rank \[based on the raw fitness values of chromosomes\] of a chromosome as the scaled fitness value.

<img width="571" height="682" alt="image" src="https://github.com/user-attachments/assets/08a8be9f-14e5-407b-8d7a-37ef4cfb8232" />

Diagram - Scaling fitness value \[shows the selection probability of chromosomes\]

A coupling operation defines how the selected chromosomes \[parents\] are paired for mating \[mating is done by performing a crossover operation over the paired parents and applying a mutation operation to the newly produced chromosome\]. This operation gives better control over the production of new chromosomes, but it can be skipped and new chromosomes can be produced as the selection operation selects parents from the population.

<img width="588" height="391" alt="image" src="https://github.com/user-attachments/assets/dae46544-5841-47b4-abc9-b62d595eeab7" />

Diagram - Coupling operation flowchart

<img width="588" height="391" alt="image" src="https://github.com/user-attachments/assets/71609525-e297-46cc-9c7d-8a98572cf003" />

Diagram - Selection operation without coupling operation flowchart

The next step performed by a genetic algorithm is the introduction of new chromosomes into a population. Offspring chromosomes can form a new population and replace the entire \[previous\] population \[non-overlapping population\], or they can replace only a few chromosomes in the current population \[overlapping population\]. For overlapping populations, the replacement operation defines which chromosomes are removed \[usually the worst chromosomes\] from the current population and which offspring chromosomes are inserted. By replacing chromosomes, there is a chance that the genetic algorithm will lose the best chromosome\[s\] \[found so far\]. To prevent this, the concept of elitism is introduced into genetic algorithms. Elitism guarantees that the best chromosome\[s\] from the current generation are going to survive to the next generation.

An algorithm performs the previously described steps one by one in sequence, and when they have been performed, it is said that a generation has passed. At the end of each generation, the genetic algorithm checks the stop criteria. Because of the nature of genetic algorithms, most of the time, it is not clear when the algorithm should stop, so a criteria is usually based on statistical information such as the number of the generation, the fitness value of the best chromosome, or the average fitness value of the chromosomes in the population, the duration of the evolution process...

<img width="559" height="495" alt="image" src="https://github.com/user-attachments/assets/7dcc5a12-0a04-4ab6-adb9-18869b3d0bf1" />

Diagram - Flowchart of a genetic algorithm \[overlapping population coupling operation\]

<img width="483" height="487" alt="image" src="https://github.com/user-attachments/assets/650a5985-fc8d-4c9a-aa13-6dd6676731de" />

Diagram - Flowchart of a genetic algorithm \[overlapping population without coupling operation\]

<img width="559" height="617" alt="image" src="https://github.com/user-attachments/assets/a5714bdb-4b41-40a8-880a-f61e260d4f48" />

Diagram - Flowchart of a genetic algorithm \[non-overlapping population with coupling operation\]