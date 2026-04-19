**Important**: before using the GAL, `GaInitialize` must be called. Also, before quitting the application, `GaFinalize` must be called.

The easiest way is to choose a multi-value chromosome's representation which supports arithmetic operations \[the `Chromosome::Representation::GaMVArithmeticChromosome<double>` class\].

After choosing a chromosome's representation, the user must define the fitness operation.

```cpp
class fFitness : public GaFitnessOperation
{
public:

    virtual float GACALL operator() (const GaChromosome*
        chromosome) const
    {
        const vector<double>& vals=
            dynamic_cast<const GaMVArithmeticChromosome<double>*>
            (chromosome)->GetCode();

        return 5*vals[0]*sin(vals[0])+1.1*vals[1]*sin(vals[1]);
    }

    virtual GaParameters* GACALL MakeParameters() const { return NULL; }

    virtual bool GACALL CheckParameters(const GaParameters&
        parameters) const { return true; }
};
```

The `fFitness` class inherits the `GaFitnessOperation` class and overrides `operator()` which calculates the fitness value of the chromosome by evaluating the actual mathematical function.

The next step is to build a chromosome configuration block (CCB) which contains:

1.  pointer to parameters of chromosomes
2.  pointer to genetic operation functors \[crossover, mutation, fitness operation, and fitness comparator\]
3.  pointer to value set which defines the domain of _`x`_ and _`y`_ variables

The class `Chromosome::Representation::GaValueInterval<T>` is used as the chromosome's value set because the domain of _`x`_ and _`y`_ variables is a continuous interval (0, 10). `GaIntervalValueSet` requires four bounds \[low and high bounds to specify the interval of the original values, and low and high bounds to specify the interval of the inverted values\] and a generator of random values.

```cpp
GaValueIntervalBound<double /> valueInt(0,10);
GaValueIntervalBound<double /> invValueInt(0,10);
GaValueInterval<double /> valueSet(valueInt,invValueInt,
    GaGlobalRandomDoubleGenerator,false);
```

The CCB should be:

```cpp
fFitness fitnessOperation;
GaChromosomeDomainBlock<double> configBlock(&valueSet,
    GaCrossoverCatalogue::Instance().GetEntryData(
    "GaMultiValueCrossover"),
    GaMutationCatalogue::Instance().GetEntryData("GaFlipMutation"),
    &fitnessOperation,
    GaFitnessComparatorCatalogue::Instance().GetEntryData(
    "GaMinFitnessComparator"),
    &chromosomeParams);
```

The CCB is defined to use the `GaMultiValuesCrossover` and `GaFlipMutation` operations. `GaMinFitnessComparator` is specified because the purpose of the algorithm is to find the minimum of the function.

When the CCB is defined, the user can build the prototype chromosome:

```cpp
GaMVArithmeticChromosome<double> prototype(2,&configBlock);
```

Besides the prototype chromosome, the user must define the population's parameters before the population object can be created:

1.  population size: 30
2.  resizable population: no \[incremental algorithm is used, which does not require resizable population\]
3.  population is sorted: yes
4.  scaled fitness is used for sorting: no
5.  tracking of the best chromosomes: 0 \[population is already sorted\]
6.  tracking of the worst chromosomes: 0 \[population is already sorted\]

```cpp
GaPopulationParameters populationParams(30,false,true,false,0,0);
```

This population object uses the default configuration, except it changes the sort comparator:

1.  selection operations: `GaSelectRouletteWheel`
2.  number of selected chromosomes: 2
3.  coupling operation: `GaInverseCoupling`
4.  offspring produced: 2
5.  replacement operation: `GaReplaceWorst`
6.  chromosomes replaced: 2
7.  scaling operation: none
8.  sort comparator: `GaMaxFitnessComparator` \[default\] changed to `GaMinFitnessComparator`

Everything is now ready to create the population object:

```cpp
GaPopulationConfiguration populationConfig;
populationConfig.SetParameters(populationParams);
populationConfig.SetSortComparator(
    &configBlock.GetFitnessComparator());

GaPopulation population( &prototype, &populationConfig );
```

This example uses an incremental genetic algorithm \[the `GaIncrementalAlgorithm` class\]. To create the algorithm's object:

```cpp
GaMultithreadingAlgorithmParams algorithmParams(1);
GaIncrementalAlgorithm algorithm(&population,algorithmParams);
```

where the user specifies the population on which the genetic algorithm will operate and the parameters of the algorithm. The constructor of the algorithm's parameters takes the number of working threads.

When the user builds a genetic algorithm for these kind of problems, it is not possible to know the exact termination criteria of the algorithm. In these situations, it is convenient to use a stop criteria based on the duration of the evolution process or its progress. One such stop criteria is a criteria based on the number of generations. The example uses only one thread because the algorithm produces only a few new chromosomes per generation.

```cpp
GaGenerationCriteriaParams criteriaParams(100000);

algorithm.SetStopCriteria(
    GaStopCriteriaCatalogue::Instance().GetEntryData(
    "GaGenerationCriteria"),&criteriaParams);
```

The constructor of the criteria's parameters takes the number of generations after which the algorithm should stop.

To monitor the evolution process, the user must specify an observer object to the genetic algorithm.

```cpp
class fObserver : public GaObserverAdapter
{
    virtual void GACALL NewBestChromosome(const GaChromosome&
        newChromosome,const GaAlgorithm& algorithm)
    {
        const vector<double>& vals=
            dynamic_cast<const GaMVArithmeticChromosome<double>&>
            (newChromosome).GetCode();
        cout << "New chromosome found:\n";
        cout << "Fitness: " << newChromosome.GetFitness() << endl;
        cout << "x: " << vals[0] << " y: " << vals[1] << endl;
    }

    virtual void GACALL EvolutionStateChanged(GaAlgorithmState
        newState,const GaAlgorithm& algorithm)
    {
        if(newState==GAS_RUNNING)
            cout << "start\n";
        else if(newState==GAS_CRITERIA_STOPPED)
            cout << "end";
    }
};
```

To register the observer:

```cpp
fObserver observer;
algorithm.SubscribeObserver(&observer);
```

And to start the algorithm:

```cpp
algorithm.StartSolving(false);
```

`StartSolving`'s parameter defines whether the algorithm should continue a previously paused evolution process \[`true`\] or it should start an entirely new process \[`false`\].
