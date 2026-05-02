Chromosome Representations
--------------------------

The Genetic Algorithm Library defines a few interfaces that enable chromosomes to be used with built-in crossover and mutation operations.

The `GaMutableCode` interface should be implemented by chromosomes that support random flipping or inverting of values in its code. This interface defines two methods: `Invert` and `Flip`. The `Invert` method should choose a defined number of chromosome's code values and invert them. The `Flip` method should change a randomly defined number of chromosome's code values.

<img width="90" height="59" alt="image" src="https://github.com/user-attachments/assets/62e49262-aad0-4bfc-8913-f58c12711368" />

Diagram - `GaMutableCode` interface

The `GaSwapableCode` interface should be implemented by chromosomes that can swap a block of chromosome's code values. This interface defines the `Swap` method.

<img width="99" height="47" alt="image" src="https://github.com/user-attachments/assets/09bb1794-7f1d-42db-ab13-dbaad8ed0f70" />

Diagram - `GaSwapableCode` interface

The `GaSizableCode` interface should be implemented by chromosomes that can change the number of values in its code. The `Insert` method should insert a defined number of random values at a specified position in the chromosome's code. The `Remove` method should remove a block of values at a specified position from the chromosome's code.

<img width="86" height="59" alt="image" src="https://github.com/user-attachments/assets/287e6fbb-233b-4c17-a5ea-dcfedc84f0e5" />

Diagram - `GaSizableCode` interface

The `GaMultiValueCode` interface should be implemented by chromosomes that can have more then one value in its code. This interface defines methods for extracting values from the chromosome's code into buffers and the initialization of chromosomes from buffers of values. The `MakeBuffer` method should make a buffer object that can store a specified number of values and return a pointer to the object. `FillBuffer` should copy a block of values at a specified position to a buffer. The `FromBuffer` method should initialize a chromosome's code with values stored in a provided buffer.

<img width="103" height="71" alt="image" src="https://github.com/user-attachments/assets/1e468109-eafb-4ea3-9116-e9257ec8624e" />

Diagram - `GaMultiValueCode` interface

The `GaCodeValuesBuffer` class is used to manage buffers for storing values from chromosomes' codes. A buffer can be used to store values from multiple chromosomes so it is suitable for combining chromosomes in crossover operations.

<img width="173" height="142" alt="image" src="https://github.com/user-attachments/assets/b9864115-5763-4cf9-b32c-d7b46ea77007" />

Diagram - `GaCodeValuesBuffer` class

The `GaArithmeticalCode` interface should be implemented by chromosomes that support arithmetic operations over values in its code. This interface defines operators for basic arithmetic operations \[+, -, \*, /\] and a method for finding the midpoint.

<img width="111" height="97" alt="image" src="https://github.com/user-attachments/assets/40c5982b-0685-4e3e-b530-4017e579f352" />

Diagram - `GaArithmeticalCode` interface

The `GaCodeValue` interface should be implemented by classes that wrap data types of values in a chromosome's code. This interface defines the `FormBuffer` method that should extract a single value \[at a specified position\] from a provided buffer. The `Initialize` method, when implemented, should randomly initialize a wrapped value.

<img width="78" height="59" alt="image" src="https://github.com/user-attachments/assets/bf6d5de4-3e89-495a-8c26-7ff06850e33e" />

Diagram - `GaCodeValue` interface

In most situations, values in a chromosome's code have constraints \[domain\]. These constraints in the library are realized via value sets. The `GaDomainChromosome` class uses a CCB that stores a pointer to a value set that defines the constraints of values in a chromosome's code.

<img width="506" height="306" alt="image" src="https://github.com/user-attachments/assets/0e1e7ddb-1e02-4a0d-bee3-1bdbbd33a95e" />

Diagram - `GaDomainChromosome` and `GaChromosomeDomainBlock` classes

The `GaValuSet` is a base class for value sets in the library.

<img width="175" height="184" alt="image" src="https://github.com/user-attachments/assets/d19ad962-9054-415d-a275-784c33f4f4c5" />

Diagram - `GaValueSet` class

The `GenerateRandom` method randomly chooses one value from a value set and returns it. The `Inverse` method returns the corresponding value from a group of inverted values. The `Belongs` method returns `true` if a specified value belongs to a value set. The `ClosestValue` returns the closest value to a specified value which belongs to a value set.

Each value set has a group of values \[called originals\] and a corresponding group of opposite values \[called inverted values\]. The `_viceVersa` member defines the treatment of the inverted values. If it is set to `true`, the inverted values are treated as valid members of the value set, which means the inverted values can be used with all the defined operations of the value set in the same way as the original values.

The `GaSingleValueSet` template class represents the value set with only one original value and one inverted value. This value set is useful for values of the chromosome's code that can have two possible states.

<img width="313" height="221" alt="image" src="https://github.com/user-attachments/assets/9df7b647-fa58-433c-adcc-0b60d93a96ee" />

Diagram - `GaSingleValueSet` class

The `GaMultiValueSet` template class represents a value set with multiple values. Each value in a group of originals has exactly one corresponding inverted value. Duplicates of original values are not allowed. Inverted values can be duplicated only if `_viceVersa` is set to `false`.

<img width="310" height="285" alt="image" src="https://github.com/user-attachments/assets/69d0dd9d-95a0-417d-899f-c61c03107985" />

Diagram - `GaMultiValueSet` class

The `GaIntervalValueSet` template class represents a value set that contains continues values in a specified interval. The bounds of the interval are defined by the `GaValueIntervalBounds` template class. Type of values in the set must have the `+`, `-`, `>`, `>=`, `<`, and `<=` operators defined. The user must provide a generator of random values that implements the `GaRandom` interface.

<img width="505" height="395" alt="image" src="https://github.com/user-attachments/assets/469fc598-4e69-4dd9-bbc9-7a8f546ec587" />

Diagram - `GaIntervalValueSet` class

The `GaUnboundValueSet` template class should be used when values of a chromosome's code has no additional constraints. The types of the stored values must have the unary `-` operator defined. The user must provide a generator of random values that implements the `GaRandom` interface. The range of values generated by this value set is determined only by the provided random generator.

<img width="328" height="247" alt="image" src="https://github.com/user-attachments/assets/3fd89528-4194-47dd-8c46-b8e22b6b954d" />

Diagram - `GaUnboundValueSet` class

`GaCombinedValueSet` can be used to merge two or more value sets into one set.

<img width="333" height="180" alt="image" src="https://github.com/user-attachments/assets/aa3eefb6-6df1-49db-ba22-9c603b20a7bb" />

Diagram - `GaCombinedValueSet` class

The `GaSingleValueChromosome` template class can be used for chromosomes representing a solution with a single value. It can be a single real or integer number or a value of any other type. This class implements only the `GaMutableCode` interface. Because `SingleValueChromosome` inherits the `GaDomainChromosome` class, the domain of the value can be controlled by a value set.

The `GaSVAChromosome` template class is suitable for chromosomes that support arithmetic operations because it implements `GaArithmeticalCode`. The data type of the chromosome's values must have the `+`, `-`, `*`, `/` operators the and operator `/` with a right-hand side operand of integer type defined. This allows chromosomes to be used with built-in arithmetic crossover operations.

<img width="345" height="586" alt="image" src="https://github.com/user-attachments/assets/072cdc38-f979-4fc9-aa70-9884a9c79dad" />

Diagram - `GaSingleValueChromosome` class

The `GaMultiValueValueChromosome` template class can be used for chromosomes which require multiple values to represent a solution. This class implements the `GaMutableCode`, `GaSwapableCode`, `GaSizableCode`, and the `GaMultiValueCode` interfaces. The `GaChromosomeValue` class is used for injecting values into a chromosome's code and extracting a value.

The `GaMVAChromosome` template class extends `GaMultiValueValueChromosome` in the same way that `GaSVAChromosome` extends `GaSingleValueValueChromosome`.

<img width="504" height="723" alt="image" src="https://github.com/user-attachments/assets/0159300d-f8f9-4fac-b673-fc68550692d5" />

Diagram - `GaMultiValueChromosome` class

The `GaBinaryChromosome` template class implements chromosomes that use binary encoding to present a solution. This class has a set of methods that encode built-in types to a binary stream and that decode the stream into the original values. `GaBinaryChromosome` uses the `GaBinaryChromosomeParams` class for parameters of the chromosomes. This class defines a probability set state when the chromosome is created.

The `GaBit` class is used for injecting bits into a chromosome's code or for extracting them.

<img width="519" height="612" alt="image" src="https://github.com/user-attachments/assets/1462611f-def8-4573-a892-b67b3284f3d0" />

Diagram - `GaBinaryChromosome` class

These classes are located in the `Chromosome::Representation` namespaces.

Built-in Fitness Comparators
----------------------------

Built-in fitness comparators are located in the `Chromosome::FitnessComparators` namespace.

<img width="367" height="152" alt="image" src="https://github.com/user-attachments/assets/0adb5912-ecbd-43db-a67d-f49c2a945477" />

Diagram - Built-in fitness comparators

There are two fitness comparators:

*   `GaMaxFitnessComparator` - used for genetic algorithms which maximize the fitness value,
*   `GaMinFitnessComparator` - used for genetic algorithms which minimize the fitness value.

Built-in Crossover Operations
-----------------------------

Built-in crossover operations are located in the `Chromosome::Crossover` namespace.

<img width="515" height="157" alt="image" src="https://github.com/user-attachments/assets/e432b01d-3d8a-46eb-8e83-6e13dc1ccd8f" />

Diagram - Built-in crossover operations

The `GaMutiValueCrossover` class implements a crossover operation which creates a child by choosing N cross points, and then it copies values from parents in turns, changing the source parent each time it reaches a chosen cross point. This operation requires chromosomes that implement the `GaMultiValueCode` interface.

<img width="393" height="256" alt="image" src="https://github.com/user-attachments/assets/1fae1c92-e33f-4c9d-9570-b1a99f225252" />

Diagram - Results of `GaMutiValueCrossover` operation

The `GaMidpointCrossover` class implements a crossover operation which creates a child by invoking the `Midpoint` method of the chosen parents. This operation requires chromosomes that implement the `GaArithmeticalCode` interface.

<img width="393" height="79" alt="image" src="https://github.com/user-attachments/assets/4fd4a000-2e32-41ca-ac6d-50b4f4143fb9" />

Diagram - Results of `GaMidpointCrossover` operation \[multi-value chromosome, type of values is `int`\]

`GaAddCrossover` invokes `operator+` of the parent chromosome and `GaSubCrossover` invokes `operator-`.

<img width="393" height="79" alt="image" src="https://github.com/user-attachments/assets/1268163e-bab1-4763-9529-6faf69880d0a" />

Diagram - Results of `GaAddCrossover` operation \[multi-value chromosome, type of values is `int`\]

<img width="393" height="79" alt="image" src="https://github.com/user-attachments/assets/bc50ee52-d005-4a46-95e3-ec0ded44f124" />

Diagram - Results of `GaSubCrossover` operation \[multi-value chromosome, type of values is `int`\]

Built-in Mutation Operations
----------------------------

Built-in crossover operations are located in the `Chromosome::Mutation` namespace.

<img width="410" height="157" alt="image" src="https://github.com/user-attachments/assets/c84f21e4-16fb-416b-bc17-ce1c5b694fa1" />

Diagram - Built-in mutation operations

The `GaSwapMutation` class implements a mutation operation which chooses two blocks of values in a chromosome's code and swaps their positions in the code \[the maximal number of values that are swapped is defined by the mutation size specified in the parameters of the chromosome\].

<img width="393" height="79" alt="image" src="https://github.com/user-attachments/assets/6f6e3fdb-3768-4bb7-aaf0-2e9ec79a12c2" />

Diagram - Results of `GaSwapMutation` operation

The `GaInvertMutation` class implements a mutation operation which chooses N values \[the maximal number of values is defined by the mutation size specified in the parameters of the chromosome\] and invert their values using the `Invert` method of the value set defined by the chromosome. This operation requires chromosomes that implement the `GaMutableCode` interface.

<img width="393" height="53" alt="image" src="https://github.com/user-attachments/assets/31437662-0f6c-4347-9398-c471aa187ed3" />

Diagram - Results of `GaInvertMutation` operation

The `GaFlipMutation` class implements a mutation operation which chooses N values \[the maximal number of values is defined by the mutation size specified in the parameters of the chromosome\] and sets their values randomly using the `GenerateRandom` method of the value set defined by the chromosome. This operation requires chromosomes that implement the `GaMutableCode` interface.

<img width="393" height="53" alt="image" src="https://github.com/user-attachments/assets/57839d9a-0c7d-43d9-8150-0a0dd5db546d" />

Diagram - Results of `GaFlipMutation` operation

Built-in Selection Operations
-----------------------------

Built-in selection operations are located in the `Population::SelectionOperations` namespace.

<img width="277" height="248" alt="image" src="https://github.com/user-attachments/assets/0dc828cd-2107-45ee-a673-7e34865abd64" />

Diagram - `GaSelectBest` and `GaSelectWorst` selection operations

The `GaSelectBest` class implements a selection operation that selects N \[defined by the selection size in the parameters of the operation\] chromosomes which are the best in the population. If the population is not sorted, the operation can only select those chromosomes that are in the best chromosomes sorted group of the population.

<img width="371" height="331" alt="image" src="https://github.com/user-attachments/assets/bc27be5f-a154-4275-b046-533d420d8242" />

`GaSelectRouletteWheel` and `GaSelectTournament` operations

The `GaSelectRouletteWheel` class implements a selection operation that selects chromosomes based on their fitness value. Fitness values of the chromosomes are used to calculate their probability of selection. When the genetic algorithm maximizes fitness, greater fitness means greater selection probability. If the genetic algorithm minimizes fitness, lower fitness means greater selection probability. The operation requires a sorted population. If the population has defined a scaling operation, the selection uses the scaled fitness values; otherwise, it uses the raw fitness values. This selection operation can select a single parent more the once, which can cause problems for some replacement operations. To avoid this, `GaSelectRouletteWheel` uses the `GaSelectDuplicatesParams` class for its parameters to control duplicates in the selection result set.

`GaSelectTournament` uses a similar method as `GaSelectRouletteWheel`. It performs N \[defined by the parameters of the operation\] "roulette wheel" selections for a single place in the selection result set. The best chromosome among the chosen is placed in the result set. This process is repeated to select all parents. The operation uses the `GaSelectTournamentParam` class for its parameters.

<img width="388" height="351" alt="image" src="https://github.com/user-attachments/assets/40b482ed-cc3e-4aa0-b88a-8b04b0e0eb44" />

Diagram - `GaSelectRandom` and `GaSelectRandomBest` operations

The `GaSelectRandom` class implements a selection operation which chooses parents randomly. The operation can select a single parent more the once, which can cause problems for some replacement operations. To avoid this, `GaSelectRandom` uses the `GaSelectDuplicatesParams` class for its parameters to control duplicates in the selection result set.

`GaSelectRandomBest` works the same way as `GaSelectRandom`, but it selects more parents than is defined by the parameters; then, it truncates the result set so it can fit to the desired selection size, leaving only the best parents in the set. The `GaRandomBestParams` class is used by this operation, and it defines the number of parents to select before the truncation.

Built-in Coupling Operations
----------------------------

Built-in coupling operations are located in the `Population::CouplingOperations` namespace.

<img width="280" height="146" alt="image" src="https://github.com/user-attachments/assets/65c266aa-b500-4824-9c9f-4ac3d28662ed" />

Diagram - Built-in coupling operations \[1\]

The `GaSimpleCoupling` operation takes the first two parents from the selection result set and then produces two offspring chromosomes using crossover operations, and each parent is bound to a child, then it takes next two parents, and so on... If all parents have been used, but more children should be produced, the operation restarts from the beginning of the selection result set until enough children are produced. This coupling uses the `GaCouplingParams` class for its parameters.

<img width="278" height="167" alt="image" src="https://github.com/user-attachments/assets/544cf9f6-2fa6-48b0-b7e0-c99d17f1bb2b" />

Diagram - `GaSimpleCoupling` operation

<img width="563" height="418" alt="image" src="https://github.com/user-attachments/assets/03af94cc-1a05-4864-8816-668f390f1b5a" />

Diagram - Built-in coupling operations \[2\]

The `GaCrossCoupling` operation takes parents sequentially from the selection result set. If all the parents have been used, but more children should be produced, the operation restarts from the beginning until enough children are produced.

<img width="287" height="176" alt="image" src="https://github.com/user-attachments/assets/986d8e56-cc03-4dc0-96f3-636011513708" />

Diagram - `GaCrossCoupling` operation

The `GaInverseCoupling` operation takes the first parents sequentially from the selection results, and the second parents are the ones who are at a distance from the last chromosome in the selection results which is equal to the distance of the first parent from the first chromosome in the result set. If all parents have been used, but more children should be produced, the operation restarts from the beginning until enough children is produced.

<img width="278" height="167" alt="image" src="https://github.com/user-attachments/assets/cd922796-b4d4-4e5e-9131-291f4ad4f286" />

Diagram - `GaInverseCoupling` operation

The `GaRandomCoupling` operation takes the first parents sequentially from the selection result set, and the second parents are chosen randomly. If all parents have been used as first parents, but more children should be produced, the operation restarts from the beginning until enough children is produced.

<img width="419" height="305" alt="image" src="https://github.com/user-attachments/assets/dd17882e-1c56-4bf8-afca-19a29d7b9e52" />

Diagram - `GaRandomCoupling` operation

`GaBestAlwaysCoupling` operation always takes chromosome with the best fitness value in the selection result set for the first parent and the second parents are sequentially taken. If all parents have been used, but more children should be produced, the operation restarts from the beginning until enough children is produced.

<img width="306" height="167" alt="image" src="https://github.com/user-attachments/assets/28414f41-a246-4f9b-b221-fe3514439f8a" />

Diagram - `GaBestAlwaysCoupling` operation

When two parents are chosen, these operations produce a specified number of children using a crossover operation. Then, they choose a child with the best fitness value among the produced children, stores the child in the coupling result set, and bounds a parent to the child. These couplings use the `GaMultipleCrossoverCouplingParams` class for parameters to control the number of produced children per parent's pair.

Built-in Replacement Operations
-------------------------------

Built-in replacement operations are located in the `Population::ReplacementOperations` namespace.

<img width="296" height="248" alt="image" src="https://github.com/user-attachments/assets/c7720700-b1b7-445a-8e16-9916f21caf33" />

Diagram - `GaReplaceWorst` and `GaReplacBest` operations

The `GaReplaceWorst` operation replaces the worst chromosomes in the population with offspring chromosomes form the provided coupling result set. If the population is not sorted, the operation can replace only those chromosomes which are stored in the worst sorted group of the population. This operation uses the `GaReplacementParams` class for its parameters.

The `GaReplaceBest` operation works the same way as `GaReplaceWorst`, but it replaces the best chromosomes in the population.

<img width="296" height="400" alt="image" src="https://github.com/user-attachments/assets/7548dd18-8812-4caf-b6a3-7fc6f03839da" />

Diagram - `GaReplaceParents` and `GaReplaceRandom` operations

The `GaReplaceParents` operation replaces the parents of the offspring chromosomes in the provided coupling result set. As mentioned, the coupling operation stores information about a chromosome's parent in the coupling result set. If this operation is used, the selection operation should not select the same chromosome more then once and the coupling operation should not bound one parent to more than one child.

The `GaReplaceRandom` operation randomly chooses chromosomes which are going to be replaced.

These two operations can remove the best chromosomes from the population; to prevent this, they implement an elitism mechanism. The `GaReplaceElitismParams` class is used by the operations and defines the number of the best chromosomes in the population that are safe from the replacement operation.

Built-in Scaling Operations
---------------------------

Built-in scaling operations are located in the `Population::ScalingOperations` namespace.

<img width="308" height="286" alt="image" src="https://github.com/user-attachments/assets/4c58efd1-cdd3-42ff-afca-53918dc85bb2" />

Diagram - `GaWindowScaling` and `GaNormalizationScaling` operations

The `GaWindowScaling` operation calculates the scaled fitness by subtracting the fitness of the worst chromosome form the fitness of the chromosome which is scaled \[`scaled_fitness = chromosome_fitness - worst_chromosome_fitness`\].

The `GaNoramlizationScaling` operation calculates the scaled fitness based on the ranking of the chromosome \[`scaled_fitness = population_size - chromosome_rank`\]. It requires a sorted population.

These operations do not require parameters.

<img width="303" height="441" alt="image" src="https://github.com/user-attachments/assets/ba1810b9-11c7-44d7-a6fb-837da3a9ecd7" />

Diagram - `GaLinearScaling` and `GaExponentialScaling` operations

The `GaLinearScaling` operation scales the fitness values using linear transformation: `scaled_fitness = a * fitness + b` \[`a` and `b` are scaling coefficients\]. `a` and `b` are calculated in the following manner:

```cpp
if( min_f > ( factor * avg_f - max_f ) / factor - 1 )
{
    a = avg_f / ( avg_f - min_f  );
    b = -1 * min_f * avg_f / ( avg_f - min_f );
}
else
{
    a = ( factor - 1 ) * avg_f / ( max_f - avg_f );
    b = avg_f * ( max_f - factor * avg_f ) / ( max_f - avg_f );
}
```

*   `min_f` - fitness value of the worst chromosome in the population
*   `max_f` - fitness value of the best chromosome in the population
*   `avg_f` - average fitness value of all chromosomes in the population
*   `factor` - scaling factor \[used to multiply the average fitness which determines the scaled fitness value of the best chromosome in the population\]

This operation cannot work with negative fitness values.

The `GaExponentialScaling` operation calculates the scaled fitness by raising a chromosome's fitness value to a specified power \[specified by the parameters of the population\].

Both operations use the `GaScaleFactorParams` class for their parameters.

Built-in Stop Criteria Operations
---------------------------------

Built-in stop criteria operations are located in the `Population::StopCriterias` namespace.

<img width="384" height="167" alt="image" src="https://github.com/user-attachments/assets/9185aaf4-4a10-42d1-9bf4-6bc1c378234e" />

Diagram - `GaGenerationCriteria` and `GaGenerationCriteriaParams` classes

`GaGenerationCriteria` is used to stop the genetic algorithm when it reaches a desired number of generations. It uses the `GaGenerationCriteriaParams` class as parameters.

<img width="410" height="398" alt="image" src="https://github.com/user-attachments/assets/b6d11657-48f5-49cb-b787-9d06841264a4" />

Diagram - `GaFitnessCriteria` and `GaFitnessCriteriaParams` classes

`GaFitnessCriteria` decides when the algorithm should stop based on the algorithm's statistical information of fitness values \[raw or scaled, such as fitness of the best chromosome, average fitness, or the fitness of the worst chromosome\]. The `GaFitnessCriteriaComparison` enumeration defines the types of comparisons that can be used to compare the desired fitness value with a specified limit. `GaFitnessCriteria` uses the `GaFitnessCriteriaParams` class as its parameters.

<img width="447" height="470" alt="image" src="https://github.com/user-attachments/assets/34e3d582-939c-4bb8-8007-b82686551ffb" />

Diagram - `GaFitnessProgressCriteria` and `GaFitnessProgressCriteriaParams` classes

`GaFitnessProgressCriteria` decides when the algorithm should stop based on the progress of the algorithm's statistical information of fitness values. This criteria measures and tracks the progress of the desired value during the generations of the algorithm. If the algorithm fails to make the desired progress in a single generation after a defined number of generations, the criteria instructs the algorithm to stop. The `GaFitnessProgressCriteriaParams` class represents the parameters for this criteria. The parameters' class also stores the history of the algorithm's progress.

Built-in Genetic Algorithms
---------------------------

Built-in genetic algorithms are located in the `Population::SimpleAlgorithms` namespace.

<img width="575" height="597" alt="image" src="https://github.com/user-attachments/assets/85fe7758-58d4-4273-8ace-d348334953c5" />

Diagram - Built-in genetic algorithms

The `GaSimplemAlgorithm` class implements a genetic algorithm with non-overlapping populations. The user needs to supply a population object \[does not have to be initialized\] when creating the genetic algorithm. The algorithm implements elitism, and a number of saved chromosomes are defined by the parameters of the algorithm \[the `GaSimpleAlgorithmParams` class\]. The algorithm works in the following manner:

1.  create copy of supplied population object
2.  initialize provided population object
3.  select parents and produce offspring chromosomes
4.  copy the best chromosome from the current population \[elitism\]
5.  insert offspring chromosomes into new population
6.  check stop criteria \[exit if reached\]
7.  switch population objects and return to step 3.

The `GaIncrementalAlgorithm` class implements a genetic algorithm that uses an overlapping population and replaces only a few chromosomes per generation \[using a replacement operation\]. The user needs to supply a population object \[does not have to be initialized\] when creating the genetic algorithm. The algorithm works in the following manner:

1.  initialize provided population object
2.  select parents and produce offspring chromosomes
3.  replace old chromosomes with offspring
4.  check stop criteria \[exit if reached\]
5.  switch population object and return to step 2.
