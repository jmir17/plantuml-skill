# Class Diagram Reference
 
Class diagrams use a syntax that mirrors programming languages, making them intuitive for developers. They support structural representations, relationships, notes, and colors.
 
---
 
## Declarative Element Types
 
```plantuml
@startuml
hide empty members
abstract        abstract
abstract class  "abstract class"
annotation      annotation
circle          circle
()              circle_short_form
class           class
class           class_stereo  <<stereotype>>
dataclass       dataclass
diamond         diamond
<>              diamond_short_form
entity          entity
enum            enum
exception       exception
interface       interface
metaclass       metaclass
protocol        protocol
record          record
stereotype      stereotype
struct          struct
@enduml
```
 
---
 
## Relations Between Classes
 
| Type | Symbol | Purpose |
|---|---|---|
| Extension | `<\|--` | Specialization (inheritance) |
| Implementation | `<\|..` | Realization of an interface |
| Composition | `*--` | Part cannot exist without the whole |
| Aggregation | `o--` | Part can exist independently |
| Dependency | `-->` | Object uses another object |
| Dependency (weak) | `..>` | Weaker form of dependency |
 
Replace `--` with `..` anywhere to get a dotted line.
 
```plantuml
@startuml
Class01 <|-- Class02
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 -- Class10
@enduml
```
 
```plantuml
@startuml
Class11 <|.. Class12
Class13 --> Class14
Class15 ..> Class16
Class17 ..|> Class18
Class19 <--* Class20
@enduml
```
 
Additional arrow head decorators:
 
```plantuml
@startuml
Class21 #-- Class22
Class23 x-- Class24
Class25 }-- Class26
Class27 +-- Class28
Class29 ^-- Class30
@enduml
```
 
---
 
## Labels and Cardinality on Relations
 
Use `:` for labels and `"quotes"` on each side for cardinality:
 
```plantuml
@startuml
Class01 "1" *-- "many" Class02 : contains
Class03 o-- Class04 : aggregation
Class05 --> "1" Class06
@enduml
```
 
Add a direction indicator with `<` or `>` in the label:
 
```plantuml
@startuml
class Car
 
Driver - Car : drives >
Car *- Wheel : have 4 >
Car -- Person : < owns
@enduml
```
 
Role labels on associations (with `/` separator):
 
```plantuml
@startuml
class User
class Item
User "owner which is very long"/1 -- "0..n"/items Item
@enduml
```
 
---
 
## Non-Letter Names and Aliases
 
Use `as` or quotes `""` for display names with spaces or special characters:
 
```plantuml
@startuml
class "This is my class" as class1
class class2 as "It works this way too"
 
class2 *-- "foo/dummy" : use
@enduml
```
 
> ⚠️ Names starting with `$` cannot be hidden/removed by name — use an alias or tag instead.
 
---
 
## Adding Fields and Methods
 
Use `:` to declare fields or methods (parentheses distinguish them):
 
```plantuml
@startuml
Object <|-- ArrayList
 
Object : equals()
ArrayList : Object[] elementData
ArrayList : size()
@enduml
```
 
Or use `{}` block syntax (type/name order is flexible):
 
```plantuml
@startuml
class Dummy {
  String data
  void methods()
}
 
class Flight {
   flightNumber : Integer
   departureTime : Date
}
@enduml
```
 
Force field/method interpretation with `{field}` / `{method}`:
 
```plantuml
@startuml
class Dummy {
  {field} A field (despite parentheses)
  {method} Some method
}
@enduml
```
 
---
 
## Visibility
 
### Field and method visibility
 
| Character | Visibility |
|---|---|
| `-` | private |
| `#` | protected |
| `~` | package private |
| `+` | public |
 
```plantuml
@startuml
class Dummy {
 -field1
 #field2
 ~method1()
 +method2()
}
@enduml
```
 
Disable visibility icons globally:
 
```plantuml
skinparam classAttributeIconSize 0
```
 
Escape leading visibility characters with `\` when they're part of a name (e.g. a destructor `\~Dummy()`).
 
### Class-level visibility
 
```plantuml
@startuml
-class "private Class" {}
#class "protected Class" {}
~class "package private Class" {}
+class "public Class" {}
@enduml
```
 
### Visibility on compositions and aggregations
 
```plantuml
@startuml
class Aaa {
    -bbb : int
    +ccc : string
    #aa : float
    +void addEntry(mmm : Entry)
    +int setFactory(ddd : string)
}
class Factory { #fff : string }
class Entry    { -yyy : int }
class Parent   {}
 
Aaa *--> "1..100" Entry   : -entries
Aaa o--> Factory           : #factory
Aaa o--> Parent            : +parent
@enduml
```
 
---
 
## Abstract and Static Modifiers
 
Use `{static}` (or `{classifier}`) and `{abstract}` at the start or end of a member line:
 
```plantuml
@startuml
class Dummy {
  {static} String id
  {abstract} void methods()
}
@enduml
```
 
---
 
## Advanced Class Body — Separators
 
Use `--`, `..`, `==`, `__` as separators (optionally with titles) to organize members:
 
```plantuml
@startuml
class User {
  .. Simple Getter ..
  + getName()
  + getAddress()
  .. Some setter ..
  + setName()
  __ private data __
  int age
  -- encrypted --
  String password
}
@enduml
```
 
---
 
## Notes and Stereotypes
 
Stereotypes use `<< >>`. Notes use `note left of`, `note right of`, `note top of`, `note bottom of`. Standalone notes link with `..`.
 
```plantuml
@startuml
class Object << general >>
Object <|--- ArrayList
 
note top of Object : In java, every class\nextends this one.
 
note "This is a floating note" as N1
note "This note is connected\nto several objects." as N2
Object .. N2
N2 .. ArrayList
 
class Foo
note left: On last defined class
@enduml
```
 
### HTML formatting in notes
 
```plantuml
@startuml
class Foo
note top of Foo
  In java, <size:18>every</size> <u>class</u>
  <b>extends</b>
  <i>this</i> one.
end note
@enduml
```
 
### Notes on specific fields or methods
 
```plantuml
@startuml
class A {
  {static} int counter
  +void {abstract} start(int timeout)
}
note right of A::counter
  This member is annotated
end note
note right of A::start
  This method is now explained in a UML note
end note
@enduml
```
 
For overloaded methods, quote the full signature:
 
```plantuml
@startuml
class A {
  +void {abstract} start(int timeoutms)
  +void {abstract} start(Duration timeout)
}
note right of A::"start(int timeoutms)"
  This method with int
end note
note right of A::"start(Duration timeout)"
  This method with Duration
end note
@enduml
```
 
### Notes on links
 
```plantuml
@startuml
class Dummy
Dummy --> Foo : A link
note on link #red: note that is red
 
Dummy --> Foo2 : Another link
note right on link #blue
  this is my note on right link
  and in blue
end note
@enduml
```
 
---
 
## Abstract Classes, Interfaces, Enums, Annotations
 
```plantuml
@startuml
abstract class AbstractList
abstract AbstractCollection
interface List
interface Collection
 
List <|-- AbstractList
Collection <|-- AbstractCollection
Collection <|- List
AbstractCollection <|- AbstractList
AbstractList <|-- ArrayList
 
class ArrayList {
  Object[] elementData
  size()
}
 
enum TimeUnit {
  DAYS
  HOURS
  MINUTES
}
 
annotation SuppressWarnings
 
annotation Annotation {
  String foo()
  String bar()
}
@enduml
```
 
---
 
## Extends and Implements Keywords
 
```plantuml
@startuml
class ArrayList implements List
class ArrayList extends AbstractList
@enduml
```
 
```plantuml
@startuml
class A extends B, C {
}
@enduml
```
 
---
 
## Hide / Show / Remove
 
```plantuml
' Hide empty members (very common)
hide empty members
 
' Selective show/hide
hide members
hide <<Serializable>> circle
show Dummy1 methods
show <<Serializable>> fields
 
' Hide by visibility
hide private members
hide protected members
 
' Hide/remove by name or tag
hide Foo2
remove Foo2
 
' Tags
class C1 $tag13
remove $tag13
restore $tag1
 
' Remove all, restore tagged
remove *
restore $tag1
 
' Hide/remove unlinked
hide @unlinked
remove @unlinked
```
 
---
 
## Generics
 
```plantuml
@startuml
class Foo<? extends Element> {
  int size()
}
Foo *- Element
@enduml
```
 
---
 
## Custom Spot Characters
 
Define a custom spot character and color in a stereotype:
 
```plantuml
@startuml
class System << (S,#FF7700) Singleton >>
class Date << (D,orchid) >>
@enduml
```
 
---
 
## Packages
 
```plantuml
@startuml
package "Classic Collections" #DDDDDD {
  Object <|-- ArrayList
}
 
package com.plantuml {
  Object <|-- Demo1
  Demo1 *- Demo2
}
@enduml
```
 
### Package styles
 
Available styles via stereotype or `skinparam packageStyle`:
 
```plantuml
@startuml
package foo1 <<Node>>      { class Class1 }
package foo2 <<Rectangle>> { class Class2 }
package foo3 <<Folder>>    { class Class3 }
package foo4 <<Frame>>     { class Class4 }
package foo5 <<Cloud>>     { class Class5 }
package foo6 <<Database>>  { class Class6 }
@enduml
```
 
### Namespace separator
 
```plantuml
' Use :: as separator
set separator ::
class X1::X2::foo { some info }
 
' Disable auto-namespace
set separator none
class X1.X2.foo { some info }
```
 
---
 
## Lollipop Interface
 
```plantuml
@startuml
class foo
bar ()- foo
@enduml
```
 
---
 
## Arrow Direction
 
Single dash for horizontal, double for vertical (default). Inject direction keywords:
 
```plantuml
@startuml
foo -left-> dummyLeft
foo -right-> dummyRight
foo -up-> dummyUp
foo -down-> dummyDown
@enduml
```
 
Shorthand: `-l-`, `-r-`, `-u-`, `-d-` or two chars `-le-`, `-ri-`.
 
Use `left to right direction` to switch the whole diagram:
 
```plantuml
@startuml
left to right direction
foo -left-> dummyLeft
foo -right-> dummyRight
@enduml
```
 
---
 
## Association Classes
 
```plantuml
@startuml
class Student { Name }
Student "0..*" - "1..*" Course
(Student, Course) .. Enrollment
 
class Enrollment {
  drop()
  cancel()
}
@enduml
```
 
---
 
## Arrows From/To Class Members
 
```plantuml
@startuml
class Foo {
  + field1
  + field2
}
class Bar {
  + field3
  + field4
}
Foo::field1 --> Bar::field3 : foo
Foo::field2 --> Bar::field4 : bar
@enduml
```
 
```plantuml
@startuml
left to right direction
class User {
  id : INTEGER
  ..
  other_id : INTEGER
}
class Email {
  id : INTEGER
  ..
  user_id : INTEGER
  address : INTEGER
}
User::id *-- Email::user_id
@enduml
```
 
---
 
## Bracketed Line Style
 
```plantuml
@startuml
class foo
foo --> bar
foo -[bold]-> bar1      : bold
foo -[dashed]-> bar2    : dashed
foo -[dotted]-> bar3    : dotted
foo -[hidden]-> bar4    : hidden
foo -[plain]-> bar5     : plain
@enduml
```
 
### Line color and thickness
 
```plantuml
@startuml
class foo
foo -[#red]-> bar1              : red
foo -[#green]-> bar2            : green
foo -[thickness=4]-> bar3       : thickness 4
foo -[#blue,dotted,thickness=8]-> bar4 : mixed
@enduml
```
 
---
 
## Inline Arrow Style
 
```plantuml
@startuml
class foo
foo --> bar                            : normal
foo --> bar1 #line:red;line.bold;text:red    : red bold
foo --> bar2 #green;line.dashed;text:green   : green dashed
foo --> bar3 #blue;line.dotted;text:blue     : blue dotted
@enduml
```
 
---
 
## Inline Class Style
 
```plantuml
@startuml
abstract   abstract
annotation annotation #pink;line:red;line.bold;text:red
class      class      #palegreen;line:green;line.dashed;text:green
interface  interface  #aliceblue;line:blue;line.dotted;text:blue
@enduml
```
 
With gradient backgrounds:
 
```plantuml
@startuml
class Foo1 #back:red;line:00FFFF
class FooDashed #line.dashed:blue
class FooDotted #line.dotted:blue
class FooBold #line.bold
class Demo1 #back:lightgreen|yellow;header:blue/red
@enduml
```
 
---
 
## Layout Helpers
 
```plantuml
@startuml
' Group classes together
together {
  class Together1
  class Together2
  class Together3
}
 
' Force layout with hidden links
Together2 -[hidden]--> Bar1
Bar1 -[hidden]> Bar2
@enduml
```
 
### Grouping inheritance arrows
 
```plantuml
' Group arrow heads when 2+ classes share the same parent
skinparam groupInheritance 2
```
 
---
 
## Skinparam
 
```plantuml
skinparam class {
    BackgroundColor PaleGreen
    ArrowColor SeaGreen
    BorderColor SpringGreen
 
    ' Stereotype-specific
    BackgroundColor<<Foo>> Wheat
    BorderColor<<Foo>> Tomato
}
skinparam stereotypeCBackgroundColor YellowGreen
skinparam stereotypeCBackgroundColor<<Foo>> DimGray
 
' Color gradient
skinparam backgroundcolor AntiqueWhite/Gold
skinparam classBackgroundColor Wheat|CornflowerBlue
```
 
> ⚠️ No space between `skinparam` parameter and `<<stereotype>>` — spaces cause all skinparams to be silently ignored.
 
---
 
## Splitting Large Diagrams
 
```plantuml
@startuml
' Split into a 2x2 grid of images
page 2x2
skinparam pageMargin 10
skinparam pageExternalColor gray
skinparam pageBorderColor black
@enduml
```
 
---
 
## Qualified Associations
 
```plantuml
@startuml
interface Map<K,V>
class HashMap<Long,Customer>
 
Map <|.. HashMap
Shop [customerId: long] ---> "customer\n1" Customer
HashMap [id: Long] -r-> "value" Customer
@enduml
```
 
---
 
## Full Example — Domain Model
 
```plantuml
@startuml ecommerce_domain
left to right direction
skinparam classAttributeIconSize 0
skinparam class {
    BackgroundColor #F8F9FA
    BorderColor #AAAAAA
    ArrowColor #555555
}
 
package "Order Management" #EAF3FC {
 
    class Order {
        - id : UUID
        - createdAt : DateTime
        - status : OrderStatus
        --
        + addItem(product : Product, qty : int) : void
        + calculateTotal() : Money
        + submit() : void
    }
 
    class OrderItem {
        - quantity : int
        - unitPrice : Money
        --
        + subtotal() : Money
    }
 
    class Product {
        - sku : String
        - name : String
        - price : Money
        - stock : int
    }
 
    enum OrderStatus {
        DRAFT
        SUBMITTED
        SHIPPED
        DELIVERED
        CANCELLED
    }
}
 
package "Customer" #FFF9E6 {
    class Customer {
        - id : UUID
        - email : String
        - name : String
    }
}
 
Customer "1" --> "0..*" Order    : places
Order "1" *-- "1..*" OrderItem  : contains
OrderItem "many" --> "1" Product : references
Order --> OrderStatus
@enduml
```
