
<img width="596" height="393" alt="image" src="https://github.com/user-attachments/assets/ce845d66-4172-4638-81cf-f40ef132afbc" />

Introduction
------------

Making a class schedule is one of those NP hard problems. The problem can be solved using a heuristic search algorithm to find the optimal solution, but it only works for simple cases. For more complex inputs and requirements, finding a considerably good solution can take a while, or it may be impossible.

Background
----------

When you make a class schedule, you must take into consideration many requirements (number of professors, students, classes and classrooms, size of classroom, laboratory equipment in classroom, and many others). These requirements can be divided into several groups by their importance. Hard requirements (if you break one of these, then the schedule is infeasible):

*   A class can be placed only in a spare classroom.
*   No professor or student group can have more then one class at a time.
*   A classroom must have enough seats to accommodate all students.
*   To place a class in a classroom, the classroom must have laboratory equipment (computers, in our case) if the class requires it.

Some soft requirements (can be broken, but the schedule is still feasible):

*   Preferred time of class by professors.
*   Preferred classroom by professors.
*   Distribution (in time or space) of classes for student groups or professors.

Hard and soft requirements, of course, depend on the situation. In this example, only hard requirements are implemented. Let's start by explaining the objects which makes a class schedule.

Objects of Class Schedule
-------------------------

### Professor

The `Professor` class has an ID and the name of the professor. It also contains a list of classes that a professor teaches.

### Students Group

The `StudentsGroup` class has an ID and the name of the student group, as well as the number of students (size of group). It also contains a list of classes that the group attends.

### Classroom

The `Room` class has an ID and the name of the classroom, as well as the number of seats and information about equipment (computers). If the classroom has computers, it is expected that there is a computer for each seat. IDs are generated internally and automatically.

### Course

The `Course` class has an ID and the name of the course.

### Class

`CourseClass` holds a reference to the course to which the class belongs, a reference to the professor who teaches, and a list of student groups that attend the class. It also stores how many seats (sum of student groups' sizes) are needed in the classroom, if the class requires computers in the classroom, and the duration of the class (in hours).

Chromosome
----------

The first thing we should consider when we deal with a genetic algorithm is how to represent our solution in such a way that it is feasible for genetic operations such as crossover and mutation. Also, we should know how to specify how good our solution is. In other words, we should be able to calculate the fitness value of our solution.

### Representation

How can we represent the chromosome for a class schedule? Well, we need a slot (time-space slot) for each hour (we assume that time is in one hour granules), for every room, every day. Also, we assume that classes cannot begin before 9am, and should finish before or at 9pm (12 hours total), and working days are from Monday to Friday (5 days total). We can use an `std::vector` with a size `12*5*number_of_rooms`. The slot should be an `std::list` because during the execution of our algorithm, we allow multiple classes during the same time-space slot. There is an additional hash map which is used to obtain the first time-space slot at which a class begins (its position in vector) from the address of the class' object. Each hour of a class has a separate entry in the vector, but there is only one entry per class in the hash map. For instance, if a class starts at 1pm and lasts for three hours, it has entries in the 1pm, 2pm, and 3pm slots.

<img width="598" height="283" alt="image" src="https://github.com/user-attachments/assets/5f2a6341-eb45-486d-b787-8eb5a94ea395" />

Figure 1 - Chromosome Representation

The `Schedule` class defines a chromosome's representation. It inherits `GaMultiValueChromosome`.

```cpp
class Schedule : public GaMultiValueChromosome<list<CourseClass*> >
{
    friend class ScheduleCrossover;
    friend class ScheduleMutation;
    friend class ScheduleFitness;
    friend class ScheduleObserver;

private:
    CourseClassHashMap _classes;

    CourseClassHashMap _backupClasses;

    // Flags of class requirements satisfaction
    mutable vector<bool> _criteria;

public:
    Schedule(GaChromosomeDomainBlock<list<CourseClass*> >* configBlock);

    Schedule(const Schedule& c, bool setupOnly);

    virtual ~Schedule() { }

    virtual GaChromosomePtr GACALL MakeCopy(bool setupOnly) const
        { return new Schedule( *this, setupOnly ); }

    virtual GaChromosomePtr GACALL MakeNewFromPrototype() const;

    virtual void GACALL PreapareForMutation();

    virtual void GACALL AcceptMutation();

    virtual void GACALL RejectMutation();

    // Returns reference to table of classes
    inline const hash_map<courseclass*, />& GetClasses() const
        { return _classes; }

    // Returns array of flags of class requirements satisfaction
    inline const vector<bool>& GetCriteria() const
        { return _criteria; }

    // Return reference to array of time-space slots
    inline const vector<list<CourseClass*>>& GetSlots() const
        { return _values; }
};
```

### Fitness

Now we need to assign a fitness value to the chromosome. As previously said, only hard requirements are used to calculate the fitness of a class schedule. This is how we do it:

*   Each class can have 0 to 5 points.
*   If a class uses a spare classroom, we increment its score.
*   If a class requires computers and it is located in the classroom with them, or it doesn't require them, we increment the score of the class.
*   If a class is located in a classroom with enough available seats, guess what, we increment its score.
*   If a professor has no other classes at the time, we increment the class's score once again.
*   The last thing that we check is if any of the student groups that attend the class has any other class at the same time, and if they don't, we increment the score of the class.
*   If a class breaks a rule at any time-space slot that it occupies, its score is not incremented for that rule.
*   The total score of a class schedule is the sum of points of all classes.
*   The fitness value is calculated as `schedule_score/maximum_score`, and `maximum_score` is `number_of_classes*5`.

The fitness values are represented by single-precision floating point numbers (`float`) in the range 0 to 1. And the operation that calculates fitness is implemented by `ScheduleFitness` class:

```cpp
class ScheduleFitness : public GaFitnessOperation
{
public:

    virtual float GACALL operator ()(
        const GaChromosome* chromosome) const;

    virtual GaParameters* GACALL MakeParameters() const
        { return NULL; }

    virtual bool GACALL CheckParameters(
        const GaParameters& parameters) const { return true; }
};
```

### Crossover

A crossover operation combines data in the hash maps of two parents, and then it creates a vector of slots according to the content of the new hash map. A crossover 'splits' hash maps of both parents in parts of random size. The number of parts is defined by the number of crossover points (plus one) in the chromosome's parameters. Then, it alternately copies parts form parents to the new chromosome, and forms a new vector of slots.

<img width="564" height="404" alt="image" src="https://github.com/user-attachments/assets/ba44cdb6-8669-4a47-9f1f-7316a6eb23c8" />

Figure 2 - Crossover operation

Crossover operation is implemented by `ScheduleCrossover` class:

```cpp
class ScheduleCrossover : public GaCrossoverOperation
{
public:
    virtual GaChromosomePtr GACALL operator ()(
        const GaChromosome* parent1,
        const GaChromosome* parent2) const;

    virtual GaParameters* GACALL MakeParameters() const
        { return NULL; }

    virtual bool GACALL CheckParameters(
        const GaParameters& parameters) const { return true; }

};
```

### Mutation

A mutation operation is very simple. It just takes a class randomly and moves it to another randomly chosen slot. The nmber of classes which are going to be moved in a single operation is defined by the mutation size in the chromosome's parameters.

Mutation operation is implemented by `ScheduleMutation` class:

```cpp
class ScheduleMutation : public GaMutationOperation
{
public:

    virtual void GACALL operator ()(
        GaChromosome* chromosome) const;

    virtual GaParameters* GACALL MakeParameters() const
        { return NULL; }

    virtual bool GACALL CheckParameters(
        const GaParameters& parameters) const { return true; }

};
```

Algorithm
---------

The genetic algorithm is fairly simple. For each generation, it performs two basic operations:

1.  Randomly selects N pairs of parents from the current population and produces N new chromosomes by performing a crossover operation on the pair of parents.
2.  Randomly selects N chromosomes from the current population and replaces them with new ones. The algorithm doesn't select chromosomes for replacement if it is among the best chromosomes in the population.

And, these two operations are repeated until the best chromosome reaches a fitness value equal to 1 (meaning that all classes in the schedule meet the requirement). As mentioned before, the genetic algorithm keeps track of the M best chromosomes in the population, and guarantees that they are not going to be replaced while they are among the best chromosomes.

The `ScheduleTest` class is the container for the parts and the configuration of the genetic algorithm:

```cpp
ScheduleTest::ScheduleTest()
{
  // initialize GAL internal structures
  GaInitialize();

  // make chromosome parameters
  // crossover probability: 80%
  // crossover points: 2
  // no "improving only mutations"
  // mutation probability: 3%
  // number of moved classes per mutation: 2
  _chromosomeParams = new GaChromosomeParams(
    0.03F, 2, false, 0.8F, 2 );

  // make CCB with fallowing setup:
  // there are no value set
  // with ScheduleCrossover, ScheduleMutation and
  // ScheduleFitness genetic operations
  // set fitness comparator for maximizing fitness value
  // use previously defined chromosome's parameters
  _ccb = new GaChromosomeDomainBlock<list<courseclass* /> >(
    NULL, &_crossoverOperation, &_mutationOperation,
    &_fitnessOperation,
    GaFitnessComparatorCatalogue::Instance().GetEntryData(
    "GaMaxFitnessComparator" ),
    _chromosomeParams );

  // make prototype of chromosome
  _prototype = new Schedule( _ccb );

  // make population parameters
  // number of chromosomes in population: 100
  // population always has fixed number of chromosomes
  // population is not sorted
  // non-transformed(non-scaled) fitness values are used
  // for sorting and tracking chromosomes
  // population tracks 5 best and 5 worst chromosomes
  GaPopulationParameters populationParams(
    100, false, true, false, 2, 0 );

  // make parameters for selection operation
  // selection will choose 16 chromosomes
  // but only 8 best of them will be stored in selection result set
  // there will be no duplicates of chromosomes in result set
  GaSelectRandomBestParams selParam( 10, false, 16 );

  // make parameters for replacement operation
  // replace 8 chromosomes
  // but keep 5 best chromosomes in population
  GaReplaceElitismParams repParam( 10, 2 );

  // make parameters for coupling operation
  // coupling operation will produce 8 new chromosomes
  // from selected parents
  GaCouplingParams coupParam( 10 );

  // make population configuration
  // use defined population parameters
  // use same comparator for sorting as comparator used by chromosomes
  // use selection operation which randomly selects chromosomes
  // use replacement operation which randomly chooses
  // chromosomes from population
  // which are going to be replaced, but keeps best chromosomes
  // use simple coupling
  // disable scaling
  _populationConfig = new GaPopulationConfiguration( populationParams,
    &_ccb->GetFitnessComparator(),
    GaSelectionCatalogue::Instance().GetEntryData(
    "GaSelectRandom" ), &selParam,
    GaReplacementCatalogue::Instance().GetEntryData(
    "GaReplaceRandom" ), &repParam,
    GaCouplingCatalogue::Instance().GetEntryData(
    "GaSimpleCoupling" ), &coupParam,
    NULL, NULL );

  // make population
  // with previously defined prototype of chromosomes
  // and population configuration
  _population = new GaPopulation( _prototype, _populationConfig );

  // make parameters for genetic algorithms
  // algorithm will use two workers
  GaMultithreadingAlgorithmParams algorithmParams( 2 );
  // make incremental algorithm with previously defined population
  // and parameters
  _algorithm = new GaIncrementalAlgorithm(
    _population, algorithmParams );

  // make parameters for stop criteria based on fitness value
  // stop when best chromosome reaches fitness value of 1
  GaFitnessCriteriaParams criteriaParams(
    1, GFC_EQUALS_TO, GSV_BEST_FITNESS );

  // sets algorithm's stop criteria (base on fitness value)
  // and its parameters
  _algorithm->SetStopCriteria(
    GaStopCriteriaCatalogue::Instance().GetEntryData(
    "GaFitnessCriteria" ), &criteriaParams );

  // subscribe observer
  _algorithm->SubscribeObserver( &_observer );
}
```

Observing
---------

The `ScheduleObserver` class handles the events that are triggered by the genetic algorithm. This class sends messages to the view window of the application. Also, you can block the caller's thread until the execution of the algorithm is not finished or stopped, by calling the `WaitEvent()` method.

If you plan to change the `NewBestChromosome` method, keep in mind that if you want to keep the best chromosome to display it, you must make a hard copy (by using the `MakeCopy` method of the `Schedule` class), because the algorithm can delete that chromosome in the next generation.

Configuration
-------------

### Configuration File

Types of objects:

1.  professor (`#prof` tag) - describes a professor.
2.  course (`#course` tag) - describes a course.
3.  room (`#room` tag) - describes a room.
4.  group (`#group` tag) - describes a students group.
5.  course class (`#class` tag) - describes a class, and binds the professor, course, and students group.

Each object begins with its tag and finishes with the `#end` tag, all tags must be in separate lines. In the body of an object, each line contains only one key and value pair (attribute) separated by an `=` character. Each attribute should be specified just one time, except for the group attribute in the `#group` object which can have multiple group attributes. Tag and key names are case sensitive. Here is a list of the objects' attributes:

1.  `#prof`

*   `id` (number, required) - ID of the professor.
*   `name` (string, required) - name of the professor.

3.  `#course`

*   `id` (number, required) - ID of the course.
*   `name` (string, required) - name of the course.

5.  `#room`

*   `name` (string, required) - name of the room.
*   `size` (number, required) - number of seats in the room.
*   `lab` (boolean, optional) - indicates if the room is a lab (has computers); if not specified, the default value is false.

7.  `#group`

*   `id` (number, required) - ID of the students group.
*   `name` (string, required) - name of the students group.
*   `size` (number, required) - number of students in the group.

9.  `#class`

*   `professor` (number, required) - ID of a professor; binds a professor to a class.
*   `course` (number, required) - ID of a course; binds a course to a class.
*   `group` (number, required) - ID of a students group; binds the students group to a class; each class can be bound to multiple students groups.
*   `duration` (number, optional) - duration of class (in hours); if not specified, the default value is 1.
*   `lab` (boolean, optional) - if the class requires computers in a room; if not specified, the default value is false.

Note that the professor, students group, and course objects must be defined before they are bound to a course class object.

### Example of a Configuration File

```
#prof
    id = 1
    name = John Smith
#end

#course
    id = 1
    name = Introduction to Programming
#end

#room
    name = R1
    lab = true
    size = 24
#end

#group
    id = 1
    name = 1O1
    size = 19
#end

#class
    professor = 1
    course = 1
    duration = 2
    group = 1
    group = 2
#end

#class
    professor = 1
    course = 1
    duration = 3
    group = 1
    lab = true
#end

#class
    professor = 1
    course = 1
    duration = 3
    group = 2
    lab = true
#end
```

### Parsing a Configuration

Parsing of a configuration file is done by the `Configuration` class. The `ParseFile` method opens and parses a configuration file. It searches for object tags and calls the appropriate method for a parsing object. The `ParseFile` method also clears a previously parsed object.

```cpp
public:
    void ParseFile(char* fileName);

private:

    Professor* ParseProfessor(ifstream& file);
    StudentsGroup* ParseStudentsGroup(ifstream& file);
    Course* ParseCourse(ifstream& file);
    Room* ParseRoom(ifstream& file);
    CourseClass* ParseCourseClass(ifstream& file);
```

To parse a file:

```cpp
Configuration::GetInstance().ParseFile( "GaSchedule.cfg" );
```

Parsed objects are kept in a hash map except for course classes, so they can be accessed easily and fast.

```cpp
private:

    hash_map<int, Professor*> _professors;
    hash_map<int, StudentsGroup*> _studentGroups;
    hash_map<int, Course*> _courses;
    hash_map<int, Room*> _rooms;

    list<CourseClass*> _courseClasses;
```

The `Configuration` class also contains the methods for retrieving the parsed information and objects.

```cpp
public:
    inline Professor* GetProfessorById(int id) //...
    inline int GetNumberOfProfessors() const //...

    inline StudentsGroup* GetStudentsGroupById(int id) //...
    inline int GetNumberOfStudentGroups() const //...

    inline Course* GetCourseById(int id) //...
    inline int GetNumberOfCourses() const //...

    inline Room* GetRoomById(int id) //...
    inline int GetNumberOfRooms() const //...

    inline const list<CourseClass*>& GetCourseClasses() const //...
    inline int GetNumberOfCourseClasses() const //...
```
