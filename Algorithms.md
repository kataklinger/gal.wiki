A genetic algorithm object is a glue for the described building blocks. It defines and controls the evolution process, and determines its end. An interface for genetic algorithms is defined by the `GaAlgorithm` class.

<img width="466" height="465" alt="image" src="https://github.com/user-attachments/assets/d770a3f6-d257-46f8-a30a-34facb1b5b73" />

Diagram - `GaAlgorithm` class

The `StartSolving`, `StopSolving`, and `PauseSolving` methods allow users to control the evolution process, and the `GetState` method can be used to obtain its current state. When the user changes any part of the algorithm \[the genetic operation or its parameters\] during runtime, the `BeginParameterChange` method should be called before any change takes place. When the user finishes changes, the user must call the `EndParameterChange` method.

The `GaAlgorithmParams` class represents the base class for the algorithm's parameters.

A genetic algorithm notifies the rest of the system about changes in the evolution process through the Observer pattern. The user must call the `SubscribeObserver` method to start receiving these notifications. When notifications are no longer required, the user can call the `UnsubscribeObserver` method. Objects that are passed to these two methods must be instances of classes inherited from the `GaObserver` \[or `GaObserverAdapter`\] class.

<img width="546" height="130" alt="image" src="https://github.com/user-attachments/assets/b717b429-7a11-4afb-b15e-2289ae0a378e" />

Diagram - Algorithm observing

`GaObserver` is the interface for the observers of the genetic algorithm. Implementations of methods of this interface are actually event handlers. When an event occurs in the genetic algorithm, the algorithm walks through the list of subscribed observers and calls the appropriate observers that handle the event.

```cpp
virtual void StatisticUpdate(
    const GaStatistics& statistics,
    const GaAlgorithm& algorithm);
```

Notifies the observer when the statistics of the algorithm has been changed. This event occurs at the end of each generation.

```cpp
void NewBestChromosome(
    const GaChromosome& newChromosome,
    const GaAlgorithm& algorithm);
```

This event occurs when the algorithm finds new chromosomes that are better than the best chromosomes previously found.

```cpp
void EvolutionStateChanged(
    GaAlgorithmState newState,
    const GaAlgorithm& algorithm);
```

The event notifies the observer when the user starts, stops, or pauses the evolution process or when the algorithm reaches the stop criteria.

Lists of observers are managed by `GaObserverList`. This class also implements the `GaObserver` interface, but instead of handling events, it routes notifications to all the subscribed observers. `operator+=` and `operator-=` are used to subscribe and unsubscribe observers.

```cpp
// subscribe observer
observerList += observer;

// ussubscribe observer
observerList -= observer;
```

When a user-defined observer inherits the `GaObserver` class, it must implement all the defined methods. Sometimes, a user does not want to receive all the events. In this case, the user can use the `GaObserverAdapter` class as the base class for the observer. The `GaObserverAdapter` class implements all the methods defined by the `GaObserver`, with default event handling; the user can override only those methods that handle the desired events.

The end of the evolution process is determined by the stop criteria. The Genetic Algorithm Library defines the `GaStopCriteria` class that represents an interface for this genetic operation. The user defined class that implements the stop criteria should override the `Evaluate` method:

```cpp
virtual bool Evaluate(
    const GaAlgorithm& algorithm,
    const GaStopCriteriaParams& parameters) const;
```

This method takes a reference to the algorithm's object whose state is evaluated and a reference to the parameters of the stop criteria. If the algorithm has reached the required state and should stop evolution, this method should return `true`. If the criteria is not reached, the method should return `false`.

`GaStopCriteriaParams` is the base class for the parameters of the stop criteria.

Some default behaviors of the genetic algorithm are implemented in the `GaBaseAlgorithm` class.

<img width="362" height="463" alt="image" src="https://github.com/user-attachments/assets/1a2cc239-8b81-44a7-ac90-412dc0691250" />

Diagram - `GaBaseAlgorithm` class

This class manages the state and state transitions of the evolution process. The following diagram illustrates the possible states of the evolution process, transitions, actions that trigger transitions, and reactions to the changes of the state.

<img width="565" height="437" alt="image" src="https://github.com/user-attachments/assets/19f65d7d-247f-46d1-bdd2-ed2212685272" />

Diagram - Algorithm's states

`GaBaseAlgorithm` implements the `StartSolving`, `StopSolving`, and `PauseSolving` methods that control the evolution process. These methods perform state checks and state transitions. When the state of the evolution process is changed, one of the following virtual methods is called: `OnStart`, `OnResume`, `OnPause`, `OnStopt`. New classes that implement specific genetic algorithms should override these methods to handle state changes.

This class also manages a list of subscribed observers, and handles runtime changes by implementing `BeginParameterChange` and `EndParameterChange` methods that protect concurrent changes from multiple threads.

Genetic algorithms are convenient for parallelization because they operate on set of independent solutions. This allows genetic algorithms to take advantage of modern multiprocessor architectures with low \[implementation and runtime\] overheads.

The Genetic Algorithm Library provides a framework for parallel execution of genetic algorithms. This framework is built around the `GaMultithreadingAlgorithm` class.

<img width="430" height="462" alt="image" src="https://github.com/user-attachments/assets/f400093d-52ab-474f-ad79-61a9e3cd74c3" />

Diagram - `GaMultithreadingAlgorithm` class

Each multithreaded algorithm has one control thread and at least one working thread \[worker\]. The control thread prepares work, and then it transfers control to the workers. After all workers finish their portion of work, the control thread gains control again and merges the results produced by the workers. This class manages all the used threads, so the user does not have to worry about the resources involved in multithreading.

The following diagram shows the control flow of a multithreaded algorithm:

<img width="474" height="652" alt="image" src="https://github.com/user-attachments/assets/48f402c2-6993-43ed-9031-09d9cb1954c9" />

Diagram - Multithreaded algorithm workflow

The `GaMultithreadingAlgorithm` class overrides the `OnStart`, `OnResume`, `OnPause`, and `OnStop` methods to control the working and control the threads.

The `ControlFlow` and `WorkFlow` methods represent the flow of the control and the working threads. These methods provide synchronization and communication between the control thread, the workers, and the rest of the system. Before the `ControlFlow` transfers control to the workers, it calls the `BeforeWorkers` method, and after the workers finish, it calls the `AfterWorkers` method. Genetic algorithm implementations can override these methods to do specific work preparations and work merging. When the worker gains control, the `WorkFlow` method calls the `WorkStep` method. This method should be used to perform all of the work that can be executed simultaneously.

The `GaMultithreadingAlgorithmParams` is the base class for the parameters of multithreaded algorithms. It defines the number of workers involved in the execution of a genetic algorithm.
