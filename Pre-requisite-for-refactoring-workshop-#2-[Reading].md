# Clean Code
## Chapter 5: Formatting
* Dependent functions should be vertically close, put caller above callee for better view

## Chapter 6: Objects and Data Structures
* The Law of Demeter: module should not know about the innards of the objects it manipulates
* Tell an object to do something, instead of asking it about its internals
* Should treate Data Transfer Object and Object differently, as DTO shouldn't have business rules, it only serves for data transfer from resources such as database or web sockets

## Chapter 7: Error Handling
* Error handling shouldn't obscures logic
* Mostly, for try-catch-finally statement, try block is like "transaction", catch block is like "rollback the change" to leave the program in a consistent state

* [Doubt] will throwing exception makes function unpure?
* Provide context with exceptions about why the operation failed and type of failure
* Use SPECIAL CASE object or Exception to handle null


# Practical Object Oriented Design in Ruby
## Chapter 2: Designing Classes with a Single Responsibility
* Code should clearly show the consequences of change
* Making class has single responsibility makes it easier for reuse
* Hide instance variables and data strucutres inside class, caller shouldn't have knowledge about them