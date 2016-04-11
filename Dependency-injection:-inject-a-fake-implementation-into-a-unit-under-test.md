There are several proven ways to create interface-based seams in your code—places
where you can inject an implementation of an interface into a class to be used in its
methods. Here are some of the most notable ways:
* Receive an interface at the constructor level and save it in a field for later use.
* Receive an interface as a property get or set and save it in a field for later use.
* Receive an interface just before the call in the method under test using one of
the following:
      * A parameter to the method (parameter injection)
      * A factory class
      * A local factory method
      * Variations on the preceding techniques
