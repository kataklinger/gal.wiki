Population objects of genetic algorithms are represented in this library by the `GaPopulation` class.

<img width="142" height="487" alt="image" src="https://github.com/user-attachments/assets/7c8993c0-6417-4419-a4ab-f73ecf0719c2" />

Diagram - `GaPopulation` class

A population object stores chromosomes and statistical information. Chromosomes in the population are represented by objects of the `GaScaledChromosome` class. Objects of this class bind chromosomes to the population. Chromosomes, generally, store data which do not depend on the population in which the chromosomes reside, but there is a portion of information about chromosomes which are dependant \[such as the scaled fitness, or the index of the chromosomes in the population\]. These data are members of the `GaScaledChromosome` class. It makes sharing of chromosomes among populations easier and more \[memory\] efficient.

Chromosomes can be stored in a population in sorted or unsorted order \[by fitness value - scaled, or raw\]. Whether the population should be sorted or not depends on other parts of the genetic algorithm \[the selection operation, for instance\], and it is controlled by the parameters of the population. It is also easier to track the best and the worst chromosomes when the population is sorted, but it is more time consuming. If it is not sorted, the population uses sorted groups \[the `GaSortedGroup` class\] to track these chromosomes. Sorted groups store the indices of the chromosomes in the population. The number of tracked chromosomes \[in both groups, the best and the worst\] is defined by the parameters of the population. It is important to notice that tracking large numbers of chromosomes is inefficient; in such cases, it is probably better to use a sorted population.

When the population is created, it does not contain any chromosomes \[it is not initialized\]. The `Initialize` method fills a population by making new chromosomes using the `MakeFromPrototype` method of the provided prototype chromosome.

<img width="560" height="687" alt="image" src="https://github.com/user-attachments/assets/7adb8106-40ed-4665-bf19-f61eb7addc93" />

Diagram - Chromosomes in the population

The `GaStatistics` class is used for storing and tracking the statistics of the population. Objects of this class stores information of the current and the previous generation of the population.

<img width="496" height="312" alt="image" src="https://github.com/user-attachments/assets/1bada2fe-0f5a-4692-8478-c410c5a1593c" />

Diagram - `GaStatistics` and support classes

The `GaStatValue` template class stores a single statistical value. The `GaStatValueType` enumeration defines the tracked statistical data. These data can be used to measure the progress of the algorithm, and they are usually employed by the stop criteria.

The behavior of the population is controlled by the parameters of the population. The `GaPopulationParameters` class manages a population's parameters.

Parameters are only one segment of a population's configuration. Configuration also includes genetic operations \[that are performed over the population - selection, coupling, replacement, and scaling\] and their parameters. The `GaPopulationConfiguration` class stores and manages configuration. Configuration can be shared among populations. The `BindPopulation` method applies configuration and binds a population to it. `UnbindPopulation` instructs a population that it should not use the configuration any more, and unbinds the population. When some aspect of the configuration is changed, all bound populations are notified.

When an object of a population's configuration is made and initialized using the default constructor, the constructor copies the default configuration. A reference to the default configuration can be obtained using the `GetDefault` method. A user can change the default configuration at run-time. At start, the default configuration is initialized to:

*   population parameters:
    *   population size: 10
    *   resizable: no
    *   sorted: yes
    *   scaled fitness value used for sorting: no
    *   track the best chromosomes: 0 \[sorted population\]
    *   track the worst chromosomes: 0 \[sorted population\]
*   fitness comparator: `GaMaxFitnessComparator`
*   selection: `GaSelectRouletteWheel`, size: 2
*   coupling: `GaInverseCoupling`, size: 2
*   replacement: `GaReplaceWorst`, size: 2
*   scaling: none

<img width="547" height="357" alt="image" src="https://github.com/user-attachments/assets/a9d33b80-158d-4e5d-a7c7-83ed88bd3ef3" />

Diagram - Management of a population's configuration

Genetic operations and their parameters are stored as a pair in the configuration. The configuration uses the `GaOperationParametersPair` class to store these pairs. A pair object stores a pointer to the operation object and a copy of the provided object of the operation's parameters.

<img width="207" height="199" alt="image" src="https://github.com/user-attachments/assets/7447aa6e-4e3c-4e7f-b1be-bbbc4d4a98b3" />

Diagram - `GaOperationParametersPair` class

An interface for selection operations are defined by the `GaSelectionOperation` class. User defined classes should override `operator()`:

```cpp
virtual void operator ()(
    const GaPopulation& population,
    const GaSelectionParams& parameters,
    GaSelectionResultSet& result) const;
```

A selection operation takes a reference to the population's object and a reference to the selection parameters. It also takes a reference to the result set which is used to store the selected chromosomes. A result set stores the indices \[in the population\] of the selected chromosomes in sorted order \[by fitness value\]. The `GaSelectionResultSet` class wraps the `GaSortdeGroup` class. The `GaSelectionOperation` class has a method `MakeResultSet` which makes a new instance of the result set and returns a reference to it. User defined classes can override this method if the selection operation requires a different type of result set.

The `GaSelectionParams` is the base class for the parameters of selection operations. This class defines only one parameter \[which is common for all selection operations\], the selection size.

<img width="288" height="419" alt="image" src="https://github.com/user-attachments/assets/898c0c7b-22e4-4a12-a604-4a7976a5862b" />

Diagram - Selection operation interface

An interface for coupling operations is defined by the `GaCouplingOperation` class. User defined classes should override `operator ()`:

```cpp
virtual void GACALL operator ()(
    const GaPopulation& population,
    GaCouplingResultSet& output,
    const GaCouplingParams& parameters,
    int workerId,
    int numberOfWorkers) const\=0;
```

A coupling operation takes a reference to the population's object and a reference to the coupling parameters. It also takes a reference to the result set \[the `GaCouplingResultSet` class\] which is used to store the produced offspring chromosomes and information about their parents.

A coupling operation can be executed concurrently by multiple working threads. The framework supplies a number of threads that execute the operation and an ID of the thread that executes the current call to the operation.

The `GaCouplingParams` is the base class for the parameters of coupling operations. This class defines only one parameter \[which is common for all coupling operations\], the number of offspring chromosomes which should be produced.

<img width="521" height="312" alt="image" src="https://github.com/user-attachments/assets/8eab0215-fe2b-451f-838b-3dc92db520c0" />

Diagram - Coupling operation interface

An interface for replacement operations is defined by the `GaReplacementOperation` class. User defined classes should override `operator()`:

```cpp
virtual void GACALL operator ()(
    GaPopulation& population,
    const GaReplacementParams& parameters,
    const GaCouplingResultSet& newChromosomes) const;
```

A replacement operation takes a reference to the population's object, a reference to the replacement parameters, and a reference to the result set of the coupling operation which contains the offspring chromosomes that should be inserted in the population.

`GaReplacementParams` is the base class for the parameters of replacement operations. This class defines only one parameter \[which is common for all replacement operations\], the number of chromosomes which should be replaced.

<img width="295" height="271" alt="image" src="https://github.com/user-attachments/assets/1ba71e65-2513-4aa0-8368-6be9c4355390" />

Diagram - Replacement operation interface

An interface for scaling operations is defined by the `GaScalingOperation` class. User defined classes should override the `operator()`, `IsRankingBase`, and `NeedRescaling` methods:

```cpp
virtual float operator ()(
    const GaScaledChromosome& chromosome,
    const GaPopulation& population,
    const GaScalingParams& parameters) const;

virtual bool IsRankingBased() const;

virtual bool NeedRescaling(
    const GaPopulation& population,
    const GaScalingParams& parameters) const;
```

*   `operator()` takes a reference to the population's object and a reference to the scaling parameters.
*   `IsRankingBased` should return `true` if the implementation of the scaling operation is based on the ranking of chromosomes. Otherwise, it should return `false`.
*   `GaScalingParams` is the base class for the parameters of the scaling operations.

Scaling can be based on values that can change from generation to generation, or it can use values that remain constant during a longer time of evaluation process, or values that are not changed at all. Scaled fitness values are calculated when a new chromosome is inserted in to the population, but the changing of the population may require rescaling of the fitness values of all the chromosomes in the population. The `NeedRescaling` method is called by the framework to check whether rescaling is required at the end of each generation. If this method returns `true`, the framework rescales the fitness values of all the chromosomes in the population.

<img width="253" height="130" alt="image" src="https://github.com/user-attachments/assets/dd142e2d-3c4a-4d39-b931-533a7d7a4901" />

Diagram - Scaling operation interface
