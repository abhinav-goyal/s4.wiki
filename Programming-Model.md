# Programming Model

## No OOP

* OOP doesn't always make sense and is to be avoided. Agents/Actors receive messages and process them
* Inanimate objects don't need methods - letter.send(dest_address) is ridiculous and to be replaced by send(letter, dest_address) if the current thread is sending the letter

* Attributes of a particular name have the same type everywhere. For example, height is always of type Length, regardless of which class it belongs to
* Classes are defined by the properties they have and not the other way around
* Attributes can, thus, be thought of as being columns in a database
* Attributes are entirely global, for an organization. They have the same type in every class, if they exist in a class


## Type System

Types can be divided into Continuous or Discrete

### Continuous Types

* All Continuous objects are of floating point types, though precision may be defined (16, 32, 64)
* Continuous objects can also specify precision in terms of significant digits. This helps the compiler warn in case of potential underflow/overflow errors
* Continuous types have units. For example, Length is defined in terms of Meters.
* Proper algebra is enforced, Length + Time not possible, Length * Frequency gives Speed, Length  / Time_Duration gives Speed

* The only Continuous class without units is Number. Number is the same as Complex (C)
* Complex has two attributes - real and imaginary
* Real (R) is a class derived from C with the constraint that imaginary == 0.0

* Counts (N) are continuous but can't have values after the decimal point. Thus, they can either be truncated or rounded off depending on the value (or ceil or floor, in some cases)
* In both these cases, only unsigned integers are needed!
* However, negative integers (Z) are useful for exponentiation, lattice coordinates, etc

### Discrete Types

* Identifiers are numbers assigned to "Objects" (more on why this is quoted in a bit) that identify the object uniquely within a set
* Enums, in a C/C++ sense, are essentially identifiers for discrete categories

* Char refers to Unicode
* ASCII is a subset of Unicode
* Each character can be thought of as an "object" belonging to a set of symbols. The identifiers are the values assigned to those symbols. Thus 65 is assigned to the symbol 'A'

### Collections

Collections are either ordered/sequenced or not.

### Sequences

Queues, LIFOs, etc

### Distributions

These are abstractions over Collections that allow/enable generating statistics, sampling, et al.



## Graph

What are objects? Actually, s4 has no objects. It has nodes!

* Nodes are connected via edges or relations.
* Attributes are relations!
* Relations are mappings from a domain set to a range/co-domain set
* Relations can be of many types - one-to-one, one-to-many, many-to-one, many-to-many
* Where the target of the relation is many, the attribute is of metatype Collection
* Generally, attributes that map to the simplest types can be stored locally
* Attributes to more complex nodes (structures, for example) will be pointer driven (aka foreign keys in a db)

### Relations

* Some relations are direct. For example, temperature of a surface, radius of a circle
* Other relations are derived. For example, circumference of a circle
* Derived relations can be expressed in terms of direct relations. For example, circumference = 2 * pi * radius
* Original relations can be **inferred** by measuring derived relations. For example, radius = circumference / (2 * pi)
* This can be thought of as a relation between relations. In this example, the relation between the relations radius and circumference is one-to-one and analytical (can be expressed as a formula)
* In other cases, the relationship between relationships might be of the other types (1-to-M, M-to-M, M-to-1) and may not be analytical
* In such cases, ML/Stats fill the gap!

### Procedures

* Procedures are algorithms that calculate relations
* Relations can be specified as DAGs. s4 generates procedures automatically, depending on target (currently on going)
 








