
Chromosomes are the central objects in a genetic algorithm. Chromosomes are defined by the `GaChromosome` class in this library.

<img width="140" height="216" alt="image" src="https://github.com/user-attachments/assets/fe8a3124-7b8a-4668-bf50-09b86eabceed" />

Diagram - `GaChromosome` class

`GaChromosome` is the interface for the actual implementations of chromosomes. This class \[interface\] defines the methods `Crossover`, `Mutation`, `CalculateFitness`, and `CompareFitness` which represent the previously described genetic operations \[mutation, crossover, fitness operation, and fitness comparator\].

The `MakeCopy` method represents a virtual copy constructor. New classes should override this method, and it should return a new instance of the chromosome's object. This method can copy an entire chromosome \[setup and coded solution\], or it can copy just the chromosome's setup \[leaving empty encoding\]. The `MakeFromPrototype` method makes a new chromosome object with the same setup as the current object, but it initializes the encoding of the solutions randomly.

Each chromosome has defined parameters \[such as crossover and mutation probability\]; these parameters are represented by the `GaChromosomeParams` class.

<img width="194" height="344" alt="image" src="https://github.com/user-attachments/assets/a68e051b-79a7-43ee-9d95-4026ecbda943" />

Diagram - `GaChromosomeParams` class

`GaChromosomeParams` defines the mutation and crossover probability, the size of the mutation, and the number of crossover points, as well as the "improving-only mutation" flag. The default chromosome parameters initialized by the default constructor are:

*   mutation probability: 3%
*   mutation size: 1 \[only one value of coded solution is mutated\]
*   only improving mutations are accepted: yes
*   crossover probability: 80%
*   number of crossover points: 1
  * 
All parameter classes in the library inherit the `GaParameters` class.

<img width="81" height="38" alt="image" src="https://github.com/user-attachments/assets/d4813c50-dedd-4785-80bf-5ce0e3ef083f" />

Diagram - `GaParameters` class

This class \[interface\] defines the `Clone` method which represents a virtual copy constructor, and it should return a pointer to the new parameters object which is the copy of the current object.

The `GaChromosomes` class is an interface, and it does not implement any behaviors. Still, some basic features are common to all chromosome types \[storing chromosome parameters and fitness value\]; these features are implemented by the `GaDefaulChromosome` class. Besides parameters, chromosomes can have other configuration data \[**C**hromosome **C**onfiguration **B**lock or CCB\], and these data are usually same for all chromosomes in the population. Storing a chromosome's configuration data is defined by the `GaChromosomeParamBlock` class.

<img width="360" height="363" alt="image" src="https://github.com/user-attachments/assets/b5194a04-23d1-41a5-bd5c-6230271adfa8" />

Diagram - `GaDefaultChromosome` and `GaChromosomeParamsBlock` classes

The `Crossover` and `Mutation` methods of the `GaDefaultChromosome` class performs these genetic operations only with probability defined by the chromosome's parameters. If the operations should be performed, these methods call `PerformCrossover` and `PerformMutation`. New chromosomes that inherit the `GaDefaultChromosome` class should override `PerformCrossover` and `PerformMutation`, not the `Crossover` and `Mutation` methods.

This class also introduces a framework for improving-only mutations. Before the mutation operation is executed, the `PrepareForMutation` method is called. This method should backup the old chromosome, and then the mutation is performed. After that, the old fitness of the chromosome \[before mutation\] and the new one are compared. If the mutation has improved fitness, it is accepted, and the `AcceptMutation` method is called; otherwise, the `RejectMutation` method is called. If the "improving-only mutation" flag is not set, mutations are immediately accepted without calls to these methods.

Crossover, mutation, and fitness operations can be implemented by inheriting the already defined class that implements specific types of chromosomes. Then, the user can override the `PerformCrossover` \[or `Crossover`\], `PerformMutation` \[or `Mutation`\], and `CalculateFitness` methods and implement specific operations for the targeted problem.

The Genetic Algorithm Library provides another way to accomplish this. These genetic operations can be defined and implemented in separated classes. Then, references to objects of these classes \[called functors\] can be stored in the CCB. This allows the user to change genetic operations at runtime \[which is not possible with the previously described method\].

<img width="530" height="568" alt="image" src="https://github.com/user-attachments/assets/8246a86f-3275-40b1-86f8-75fb2cc1c89d" />

Diagram - `GaDynamicOperationChromosome` class and interfaces for genetic operations

`GaDynamicOperationChromosome` overrides the `PerformCrossover`, `PerformMutation`, `CalculateFitness`, and `CompareFitnesses` methods, and routes calls to functors of genetic operations stored in the CCB.

The CCB, represented by the `GaChromosomeOperationsBlock` class, stores these functors.

`GaCrossoverOperation` is the interface for the crossover operation. User defined classes should override `operator()`:

```cpp
virtual GaChromosomePtr operator ()(
    const GaChromosome* parent1,
    const GaChromosome* parent2) const;
```

The parameters are pointers to the parents that are used by the crossover operation. The operator should return a smart pointer to the produced offspring chromosome.

`GaMutationOperation` is the interface for the mutation operation. The user defined classes should override `operator()`:

```cpp
virtual void operator ()(GaChromosome* chromosome) const;
```

This operator takes \[as parameter\] a pointer to the chromosome on which this operation should be performed.

`GaFitnessOperation` is the interface for the fitness operation. The user defined classes should override `operator()`:

```cpp
virtual float operator ()(const GaChromosome* chromosome) const;
```

This operator takes \[as parameter\] a pointer to the chromosome on which this operation should be performed, and returns the calculated fitness value of the chromosome.

The last operation is the fitness comparator. The interface for fitness comparators are defined by the `GaFitnessComparator` class. The user defined classes should override `operator()`:

```cpp
virtual int operator ()
    float fitness1,
    float fitness2) const;
```

This operator takes two fitness values as parameters, and returns an integer:

1.  `-1` if the first fitness value is lower than the second
2.  `0` if these two values are equal
3.  `1` if the first value is higher than the second

All classes that implement genetic operations in the library inherit the `GaOperation` class.

<img width="233" height="50" alt="image" src="https://github.com/user-attachments/assets/05ba62e1-ccc2-4d5b-bec2-ddb3f316bfd0" />

Diagram - `GaOperation` class

`MakeParameters` makes the parameters object that is needed by the operation, and returns a pointer to the object. If the operation does not require parameters, the method can return a `NULL` pointer. The `CheckParameters` method checks the validity of the provided parameters, and returns `true` it they are valid, or `false` if they are invalid. All genetic operations must implement these two methods.

The Genetic Algorithm Library is designed to use stateless objects of genetic operations \[functors\]. Following that design, all built-in operations are stateless, but the library can handle user defined operations whose objects are not stateless.
