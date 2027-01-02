---
title: 'C++ Special Member Functions'
published: 2027-1-4
draft: false
description: 'Tips for C++: Looking into C++ Rules of "Zero", "Three", "Five", "Six", and "Seven".'
series: 'Cpp Tips'
tags: ['cpp', 'c++98', 'c++11']
---

# C++ Tip Series
For all the code in this series, the repository is located [here](https://github.com/KielCruey/cpp-tips) in the 'cpp-tips' directory. Look for the directory with the same name as the article's title.

# Brief History of Special Member Functions
All classes, especially user-defined classes, have hidden special member functions when you define a class, which help with memory management, resource management, life-time scheduling, and class behaviors. 
In c++, the compiler by default generates and defines if and when they are used, however the programmer may explicitly overwrite them and define them. 
These functions are  **called special member functions**. 

A good rule of thumb is, if your defining something other than the default constructor, then your managing resources and you should use RAII (Nash, 2022).

C++ uses an idiom called [RAII](https://en.cppreference.com/cpp/language/raii) or [Resources Acquisition is Initialization](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization), which the use of a class's constructor and destructor that obeys these principles.
Moreover, the **rule of** "three", "five", and "six" (in c++) adds more function mechanisms to the basic constructor and destructor rules.
The **rule of** ... idioms, which are community guidelines, determine how much class control and optimization to the programmer when designing a user-defined class.

## Special Member Function and STL Versions
For ``c++98``, only four special member functions where available: 
* default destructor -- Class()
* destructor -- ~Class()
* copy constructor -- Class(const &Class obj)
* copy assignment operator -- Class& operator=(const Class& obj)

Then in ``c++11``, the two more special member functions were added:
* move constructor -- Class(Class&& other)
* move assignment operator -- Class& operator=(Class&& obj)

## Special Member Function Breakdowns
Let's examine the special member functions, and comment and illustrate the importance of each class's function. 
Explain why the are used, and when should you use the particular special member function.
Additionally, let's write some concrete examples for some standard use for them.

Before looking to the details of special member functions, there's two keywords that you should get familiar:

``default`` and ``delete``.

### Constructor
The purpose of the constructor is to create and initialize the resources for that particular object. 
It gives the object its original values during the object creation process the constructor give a mechanism to support proper acquisitions of class resources. 

The beauty of the constructor is the programmer is allowed to define multiple constructors via [functional overloading](https://learn.microsoft.com/en-us/cpp/cpp/function-overloading?view=msvc-180).
The programmer is allowed to have multiple constructors depending on what input information is given.

``` c++ title="constructor/constructor.cpp"



```


### Destructor
The purpose of the destructor is to release of the resources from a particular object. The destructor tells the object how exactly free member variable's memory space.

### Copy Constructor
The purpose of the copy constructor is to copy all the member variables of a current object into a newly created object. By default, the copy constructor will perform a shallow copy, which the new object will only reference the old object's member variables. 

However, if the user definition is implemented correctly, the copy constructor will perform a deep copy.

### Copy Assignment Operator
The purpose of the copy assignment operator is to copy all the member variables already two existing "equivalent class" objects. Effectively it will rewrite over one object's data. 

### Move Constructor
The purpose of the move constructor is to transfer ownership of one object's data to another newly created object's data. Unlike the copy constructor that does an expensive deep copy, the move constructor hands-off the data, which is a much faster process. 

It's important to note that this process doesn't delete any objects, but it does make the data of the transferred object all null.

The idea of a temporary object, or an unnamed object, will be used.

### Move Assignment Operator
The purpose of the move assignment operator is to transfer all the object's member variables to another existing object's member variables.


## Special Member Function Completed Example
``` c++ title="example/special-member-function.inl"
inline std::string Motorcycle::getMake() {
	return this->make;
}

inline std::string Motorcycle::getModel() {
	return this->model;
}

inline int * Motorcycle::getSerialNumber() {
	return this->serialNumber;
}

inline void Motorcycle::setMake(std::string make) {
	this->make = make;
}

inline void Motorcycle::setModel(std::string model) {
	this->model = model;
}

inline void Motorcycle::setSerialNumber(int * serialNumber) {
	this->serialNumber = serialNumber;
}
```


``` c++ title="example/special-member-function.hpp"
#include <string>
#include <iostream>
#include <vector>

class Motorcycle
{
public:
	Motorcycle(std::string make = "N/A", 
			   std::string model = "N/A",
			   int * serialNumber = nullptr); // constructor
	~Motorcycle(); // destructor
	Motorcycle(const Motorcycle & motorcycle); // copy constructor
	Motorcycle& operator= (const Motorcycle& motorcycle); // copy assignment
	Motorcycle(Motorcycle&& motorcycle); // move constructor
	Motorcycle& operator=(Motorcycle&& motorcycle) noexcept; // move assignment

	// getters/setters
	inline std::string getMake();
	inline std::string getModel();
	inline int * getSerialNumber();
	inline void setMake(std::string make);
	inline void setModel(std::string model);
	inline void setSerialNumber(int * serialNumber);

private:
	std::string make;
	std::string model;
	int * serialNumber;
};

#include "special-member-functions.inl"
```

``` c++ title="example/special-member-function.cpp"
#include "special-member-functions.hpp"

static void printToConsole(std::string toConsole) {
	std::cout << toConsole << std::endl;
}

// ========= Motorcycle =========
// The constructor just allows the objects of a class to be declared and will initialize any variables in the class.
// Upon creation of the object, the constructor requires parameter and initializes those values.
// The constructor can create stack or heap memory, which is determined by the constructor.
Motorcycle::Motorcycle(std::string make,
					   std::string model, 
					   int * serialNumber) :
	make(make),
	model(model)
{
	// creating heap memory
	if (serialNumber == nullptr) { this->serialNumber = 0; }
	else { this->serialNumber = new int(*serialNumber);	}

	printToConsole("Motorcycle created");
}

// The destructor is responsible for the necessary cleanup needed by a class when its lifetime ends.
// Essentially, deletes or releases any dynamic mememory when parameters in the class are on the heap.
Motorcycle::~Motorcycle() {
	delete serialNumber; // dynamically allocated int

	printToConsole("Motorcycle deleted");
}

// The default copy constructor is a shallow copy.
// This copy constructor deep copies member variables, because heap memory is used.
// Deep copying is only needed for pointers, because copys only the address of the dynamic memory.
// It also needs to create a new block of memory during the copy.
Motorcycle::Motorcycle(const Motorcycle& motorcycle) :
	make(motorcycle.make),
	model(motorcycle.model),
	serialNumber(new int(*motorcycle.serialNumber))
{
	printToConsole("Motorcycle deep copy");
}

// An assignment operator is used to replace the data of a previously initialized object with some other object's data.
// This assumes that both objects are created and by using the = operator, all member variables should get copied.
Motorcycle& Motorcycle::operator= (const Motorcycle& motorcyle){
	// transfering data to newly created object
	this->make = motorcyle.make;
	this->model = motorcyle.model;

	if (motorcyle.serialNumber == nullptr) { this->serialNumber = 0; }
	else { this->serialNumber = new int(*motorcyle.serialNumber); }

	return *this;
}

// For the move constructor and move assigment functions, the && means a r-value, which is of type unnamed temporary object.
// The concept of moving is most useful for objects that manage the storage they use, such as objects that allocate storage with new and delete keyword.

// For the move constructor, the content is actually transferred from one object (the source) to the other (the destination).
// This moving only happens when the source of the value is an unnamed object or an rvalue.
// Unnamed objects are objects that are temporary in nature, and thus haven't even been given a name. 
// Typical examples of unnamed objects are return values of functions or type-casts.
Motorcycle::Motorcycle(Motorcycle&& motorcycle) :
	make(motorcycle.make),
	model(motorcycle.model)
{
	// when transfering the data from one object to another, must delete the object that's being moved dynamic memory 
	if (motorcycle.serialNumber == nullptr) { this->serialNumber = 0; }
	else { this->serialNumber = new int (*motorcycle.serialNumber); }

	// for all dynamic memory, need to set the values to nullptr to prevent a dandling pointer
	// the memory will be cleared up my the destructor, however need to 'erase' the pointer.
	motorcycle.serialNumber = nullptr;
}

// The move assignment operator = is used for transferring a temporary or unnamed object to an existing object.
Motorcycle& Motorcycle::operator= (Motorcycle&& motorcycle) noexcept
{
	// transfering data to newly created object
	this->make = motorcycle.make;
	this->model = motorcycle.model;
	
	if (motorcycle.serialNumber == nullptr) { this->serialNumber = 0; }
	else { this->serialNumber = new int(*motorcycle.serialNumber); }

	// when the data is transfered, the copied object need to clear heap memory
	motorcycle.serialNumber = nullptr;

	return motorcycle;
}

// ========= Client Code =========
static void constructorDestructorExample() {
	Motorcycle* motorcycle = new Motorcycle("Yamaha", "Sport Touring", new int(98765)); // constructor
	delete motorcycle; //destructor
}

static void copyConstructorExample() {
	Motorcycle motor = Motorcycle("Harlely-Davison", "Nightster", new int(12345));
	Motorcycle cycle = motor;

	// changing 'motor' object doesn't change 'cycle' object because of deep copy
	motor.setMake("Honda");
	motor.setModel("Roadster");
	motor.setSerialNumber(new int(11111));
}

static void copyAssignmentOperator() {
	Motorcycle mCycle = Motorcycle("Honda", "Roadster", new int(44444));
	Motorcycle bike;
	bike = mCycle;

	// chaning 'bike' object doesn't change 'mCycle' object
	bike.setMake("BMW");
	bike.setModel("Sidecar");
	bike.setSerialNumber(new int(99999));
}

static void moveConstructorExample() {
	std::vector<Motorcycle> vMotorcycle;

	// calls the move constructor because the Motorcycle is an unnamed object as the vector's parameter
	vMotorcycle.push_back( Motorcycle("Indian", "Roadster", new int(22222)) );
}

static void moveAssignmentExample() {
	Motorcycle motorcycle;

	// move assignment invoked because created a unnamed object, which is a rvalue
	motorcycle = Motorcycle("Unbranded", "Monster", new int(414)); 
}

// ========= Main =========
int main() {
	constructorDestructorExample();
	copyConstructorExample();
	copyAssignmentOperator();
	moveConstructorExample();
	moveAssignmentExample();

	return 0;
}
```

## Rule of X
### Rule of Zero
don't define any of the special member functions

### Rule of Three
* destructor
* copy constructor
* copy assignment operator

### Rule of Five
* destructor
* copy constructor
* copy assignment operator
* move constructor
* move assignment operator

### Rule of Six
* default destructor
* destructor
* copy constructor
* copy assignment operator
* move constructor
* move assignment operator

### Rule of Seven
* default destructor
* destructor
* copy constructor
* copy assignment operator
* move constructor
* move assignment operator
* friend swap

# Resources
Nash, P. (2022, October 11). The rules of three, five and zero in C++. Sonar. https://www.sonarsource.com/blog/the-rules-of-three-five-and-zero/

C++: rule of 0, 3, 5, and 6. (n.d.). Gist. https://gist.github.com/MangaD/c00f23c66156fec4922c4d6ea6da234b

