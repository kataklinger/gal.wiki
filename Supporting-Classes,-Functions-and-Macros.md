Threading
---------

The Genetic Algorithm Library contains a set of classes, data types, and macros that isolate platform-dependent threading. The `GaThread` class wraps and controls system threads.

<img width="564" height="325" alt="image" src="https://github.com/user-attachments/assets/01d39cc7-08f0-4277-aced-a92f69eb3fdd" />

Diagram - `GaThread` class

The `GaThreadStatus` enumeration defines the possible states of the thread and the `GaThreadParameter` structure is used to store the start parameters of the thread.

The threading data types defined by the library:

| SystemThread            | This type defines the system specific type for storing thread objects.                                                                           |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `ThreadID`              | Variables/objects of this type are used for storing IDs of system threads. This type hides system specific types which are used for the purpose. |
| `ThreadFunctionPointer` | This type defines a pointer to a function that is used as a thread's entry point.                                                                |
| `ThreadFunctionReturn`  | This type is used as a return value type for a function which is used as a thread's entry point.                                                 |

This type is used as a return value type for a function which is used as a thread's entry point.

`GaCriticalSection` isolates system-specific protection of critical sections from concurrent access by multiple threads. The `GaSectionLock` class is used for automatic locking and unlocking of critical section objects.

```cpp
// ...

GaCriticalSection _criticalSection;

// ...

void SomeMethod()
{
    // automatically acquires lock on _criticalSection synchronization object
    GaSectionLock lock( &_criticalSection, true );

    // ...critical section code...

    // lock object is destroyed when execution leave this scope
    // destructor of the object releases lock on used critical section object
}
```

<img width="355" height="92" alt="image" src="https://github.com/user-attachments/assets/e1695698-41e7-4ee0-85bc-a4a0aa2944ba" />

Diagram - `GaCriticalSection` and `GaSectionLock` classes

The Genetic Algorithm Library defines macros that make synchronization with critical section objects easier. These macros are described later.

Synchronization data types:

|                      |                                                                                                        |
|----------------------|---------------------------------------------------------------------------------------|
| `SysSyncObject`      |  System-specific synchronization objects that is used by the GaCriticalSection class. |
| `SysSemaphoreObject` |  System-specific semaphore objects.                                                   |
| `SysEventObject`     |  System-specific event objects.                                                       |

Synchronization functions:

|                                                                                       |                                                                                                                                                          |
|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bool MakeSemaphore(<SysSemaphoreObject& semaphore, int maxCount, int initialCount);` | Creates an operating system object for a semaphore and to initialize it.                                                                                 |
| `bool DeleteSemaphore(SysSemaphoreObject& semaphore);`                                | Frees the operating system semaphore object.                                                                                                             |
| `bool LockSemaphore(SysSemaphoreObject semaphore);`                                   | Acquires access to a critical section protected by a semaphore.                                                                                          |
| `bool UnlockSemaphore(SysSemaphoreObject semaphore, int count);`                      | Releases access to a critical section protected by a semaphore.                                                                                          |
| `bool MakeEvent(SysEventObject& event, bool intialState);`                            | Creates an operating system object for an event and to initialize it.                                                                                    |
| `bool DeleteEvent(SysEventObject& event);`                                            | Frees an operating system event object.                                                                                                                  |
| `bool WaitForEvent(SysEventObject& event);`                                           | Blocks a calling thread until an event reaches the signaled state. When the calling thread is released, an event is restarted to the non-signaled state. |
| `bool SignalEvent(SysEventObject& event);`                                            | Sets an event to the signaled state.                                                                                                                     |

Synchronization macros:

|                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ATOMIC_INC(VALUE)`             | Atomically increments `VALUE` by one, and returns the new value.                                                                                                                                                                                                                                                                                                                                                                                                       |
| `ATOMIC_DEC(VALUE)`             | Atomically decrements `VALUE` by one, and returns the new value.                                                                                                                                                                                                                                                                                                                                                                                                       |
| `SPINLOCK(LOCK)`                | Protects a critical section with spinlock. `LOCK` must be a variable of `int` type. To release a spinlock, the `LOCK` variable should be set to 0.                                                                                                                                                                                                                                                                                                                     |
| `DEFINE_SYNC_CLASS`             | Inserts members to a class which are needed to synchronize access to an instance of the class. The `LOCK_OBJECT` and `LOCK_THIS_OBJECT` macros are used to synchronize access to an object.                                                                                                                                                                                                                                                                            |
| `LOCK(LOCK_NAME)`               | Acquires access to a critical section protected by the synchronization object (`GaSectionLock` or `GaCriticalSection`).                                                                                                                                                                                                                                                                                                                                                |
| `UNLOCK(LOCK_NAME)`             | Exits a critical section and releases access to the synchronization object (`GaSectionLock` or `GaCriticalSection`).                                                                                                                                                                                                                                                                                                                                                   |
| `LOCK_OBJECT(LOCK_NAME,OBJECT)` | Acquires access to an object with a built-in synchronizer and prevents concurrent access. It instantiates a `GaSectionLock` object with the name LOCK_NAME, and acquires access to the object. When execution leaves the scope in which `LOCK_OBJECT` is specified, the `GaSectionLock` object is destroyed and access to the locked object is released. Unlocking access to the object before leaving the scope can be done by calling the `UNLOCK(LOCK_NAME)` macro. |
| `LOCK_THIS_OBJECT(LOCK_NAME)`   | Acquires access to this and prevents concurrent access. It declares and instantiates a `GaSectionLock` object with the name `LOCK_NAME` and acquires access to this object. When execution leaves the scope in which `LOCK_OBJECT` is specified, the `GaSectionLock` object is destroyed and access to this object is released. Unlocking access to the object before leaving the scope can be done by calling the `UNLOCK(LOCK_NAME)` macro.                          |

To use the `LOCK_OBJECT` and `LOCK_THIS_OBJECT` macros to synchronize access to an object, the class of the object must use the `DEFINE_SYNC_CLASS` macro that injects members used by these macros.

Injected members are:

*   `mutable GaCriticalSection _synchronizator` attribute and
*   `GaCriticalSection* GACALL GetSynchronizator() const` method

```cpp
class SomeClass
{
    DEFINE_SYNC_CLASS

    // rest of the class declaration
};
```

The user can use macros to synchronize access to an object of the class.

```cpp
void SomeMethod()
{
    SomeClass obj;

    // Declares GaSectionLock object obj_lock that
    // use critical section object embedded into obj object
    LOCK_OBJECT( obj_lock, obj );

    // ...critical section code...

    // lock is released automatically
    // by destroying obj_lock object
}
void SomeClass::SomeMethod()
{
    // Declares GaSectionLock object obj_lock that
    // use critical section object embedded into this object
    LOCK_THIS_OBJECT( obj_lock );

    // ...critical section code...

    // lock is released automatically
    // by destroying obj_lock object
}
```

If a critical section ends before the end of the scope, the `UNLOCK` macro can be used to unlock the critical section object.

```cpp
void SomeClass::SomeMethod()
{
    // Declares GaSectionLock object obj_lock that
    // use critical section object embedded into this object
    LOCK_THIS_OBJECT( obj_lock );

    // ...critical section code...

    // release lock on critical section object
    UNLOCK( obj_lock );

    // ...non-critical code...

    // section can be locked again using same lock object
    LOCK( obj_lock );

    // ...critical section...
}
```

Locking a critical section is possible without using `GaSectionLock` objects. The `LOCK` and `UNLOCK` macros can be used directly on critical section objects.

```cpp
// ...

GaCriticalSection _criticalSection;

// ...

void SomeMethod()
{
    // lock critical section object
    LOCK( _criticalSection );

    // ...critical section code...

    // release lock
    UNLOCK( _criticalSection );
}
```

Catalogues
----------

Catalogues are used to store available genetic operations. Each type of genetic operation has its own catalogue. Genetic operations are stored in a catalogue as a pair \[operation name and pointer to the operation object\]. The name of the operation must be unique in the catalogue. The user can obtain a pointer to the operation object (functors) by specifying the operation name. The `GaCatalogue` template class manages the catalogues.

<img width="432" height="249" alt="image" src="https://github.com/user-attachments/assets/b7fcda34-3dd5-4b10-8f66-292471962f89" />

Diagram - `GaCatalogue` class

The `GaCatalogueEntry` class is used to store pointers to genetic operation objects and the name under which it is registered in the catalogue.

The `Register` and `Unregister` methods add or remove genetic operations from a catalogue. The `GetEntryData` method finds genetic operations by their names.

The Genetic Algorithm Library defines eight built-in catalogues:

*   `GaCrossoverCatalogue`
*   `GaMutationCatalogue`
*   `GaFitnessComparatorCatalogue`
*   `GaSelectionCatalogue`
*   `GaCouplingCatalogue`
*   `GaReplacementCatalogue`
*   `GaScalingCatalogue`
*   `GaStopCriteriaCatalogue`

Before a catalogue for specific types of operations can be used, the `MakeInstance` method must be called. `FreeInstance` should be called after the catalogue is no loner needed. For built-in catalogues, these methods are called during the initialization and the finalization of the library. For user-defined catalogues, the user must manually call these methods.

```cpp
// using built-in catalogue
GaSelectionOperation* select =
    GaSelectionCatalgoue::Instance().GetEntryData(
    "GaRandomSelect" );

// user-defined catalogue
GaCatalgoue<UserOperationType>::MakeInstance();

// register
GaCatalgoue<UserOperationType>::Instance().Register(
    "UserOperation1", new UserOperation1() );
GaCatalgoue<UserOperationType>::Instance().Register(
    "UserOperation2", new UserOperation2() );

// retrieve data
UserOperationType* operation =
    GaCatalgoue<UserOperationType>::Instance().GetEntryData(
    "UserOperation1" );

// unregister
GaCatalgoue<UserOperationType>::Instance().Unregister(
    "UserOperation1");

// free resources used by catalogue
GaCatalgoue<UserOperationType>::FreeIntance();
```

Catalogues manage the memory used by objects that are registered.

Random Number Generators
------------------------

The `GaRandomGenerator` class implements the _RANROT_ algorithm for generating random numbers. It generates a 64-bit wide integer \[two 32-bit integers\] at a time. All other built-in random number generators in the library are built on top of this class.

| Data type   | Interval          | Class name        | Global object                    |
|-------------|-------------------|-------------------|----------------------------------|
| `int`       | 0-2147483647      | `GaRandomInteger` | `GaGlobalRandomIntegerGenerator` |
| `float`     | (0, 1)            | `GaRandomFloat`   | `GaGlobalRandomFloatGenerator`   |
| `double`    | (0, 1)            | `GaRandomDouble`  | `GaGlobalRandomDoubleGenerator`  |
| `boo`l      | `true` or `false` | `GaRandomBool`    | `GaGlobalRandomBoolGenerator`    |

<img width="435" height="699" alt="image" src="https://github.com/user-attachments/assets/d324e41d-23b7-4a71-941f-7cd8a69ef9dc" />

Diagram - Random number generators

These random number generator classes have methods that generate numbers in a predefined interval, between a predefined minimum and a user-defined maximum and a between user-defined minimum and maximum. `GaRandomBool` has two additional methods that specify the probability of the `true` value being generated.
