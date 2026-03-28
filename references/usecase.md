
# Use Case Diagram Reference
 
Use case diagrams capture the dynamic behavior of a system by illustrating its use cases and the roles that interact with them. They are essential for specifying functional requirements and providing a high-level view for stakeholders.
 
---
 
## Defining Use Cases
 
Use cases are enclosed in parentheses `()` (two parentheses resemble an oval). You can also use the `usecase` keyword, and optionally assign an alias with `as`.
 
```plantuml
@startuml
(First usecase)
(Another usecase) as (UC2)
usecase UC3
usecase (Last\nusecase) as UC4
@enduml
```
 
---
 
## Defining Actors
 
Actor names are enclosed between colons `:Actor:`. You can also use the `actor` keyword and assign aliases with `as`.
 
```plantuml
@startuml
:First Actor:
:Another\nactor: as Man2
actor Woman3
actor :Last actor: as Person1
@enduml
```
 
### Actor styles
 
```plantuml
' Default: stick figure
:User: --> (Use)
 
' Awesome man
skinparam actorStyle awesome
:User: --> (Use)
 
' Hollow man
skinparam actorStyle Hollow
:User: --> (Use)
```
 
---
 
## Basic Links
 
Use `-->` to link actors and use cases. More dashes = longer arrow. Add labels with `:`.
 
```plantuml
@startuml
User -> (Start)
User --> (Use the application) : A small label
 
:Main Admin: ---> (Use the application) : This is\nyet another\nlabel
@enduml
```
 
---
 
## Use Case Descriptions
 
Use quotes to write multi-line descriptions. Separate sections with `--`, `..`, `==`, or `__` (optionally with titles).
 
```plantuml
@startuml
usecase UC1 as "You can use
several lines to define your usecase.
You can also use separators.
--
Several separators are possible.
==
And you can add titles:
..Conclusion..
This allows large description."
@enduml
```
 
> Note: `usecase <alias> as "description"` and `usecase "description" as <alias>` are both valid but have reversed order — be consistent.
 
---
 
## Packages and Rectangles
 
Use `package` or `rectangle` to group actors or use cases.
 
```plantuml
@startuml
left to right direction
actor Guest as g
package Professional {
  actor Chef as c
  actor "Food Critic" as fc
}
package Restaurant {
  usecase "Eat Food" as UC1
  usecase "Pay for Food" as UC2
  usecase "Drink" as UC3
  usecase "Review" as UC4
}
fc --> UC4
g --> UC1
g --> UC2
g --> UC3
@enduml
```
 
Use `rectangle` for a cleaner box display:
 
```plantuml
@startuml
left to right direction
actor "Food Critic" as fc
rectangle Restaurant {
  usecase "Eat Food" as UC1
  usecase "Pay for Food" as UC2
  usecase "Drink" as UC3
}
fc --> UC1
fc --> UC2
fc --> UC3
@enduml
```
 
---
 
## Extension (Inheritance)
 
Use `<|--` to show that one actor or use case extends another.
 
```plantuml
@startuml
:Main Admin: as Admin
(Use the application) as (Use)
 
User <|-- Admin
(Start) <|-- (Use)
@enduml
```
 
---
 
## Include and Extend Relationships
 
Use `.>` with `: include` or `: extends` labels (UML convention):
 
```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
actor customer
actor clerk
rectangle checkout {
  customer -- (checkout)
  (checkout) .> (payment) : include
  (help) .> (checkout) : extends
  (checkout) -- clerk
}
@enduml
```
 
---
 
## Notes
 
Use `note left of`, `note right of`, `note top of`, `note bottom of` for attached notes. Standalone notes can be linked with `..`.
 
```plantuml
@startuml
:Main Admin: as Admin
(Use the application) as (Use)
 
User -> (Start)
User --> (Use)
Admin ---> (Use)
 
note right of Admin : This is an example.
 
note right of (Use)
  A note can also
  be on several lines
end note
 
note "This note is connected\nto several objects." as N2
(Start) .. N2
N2 .. (Use)
@enduml
```
 
---
 
## Stereotypes
 
Add stereotypes with `<< >>` on both actors and use cases.
 
```plantuml
@startuml
User << Human >>
:Main Database: as MySql << Application >>
(Start) << One Shot >>
(Use the application) as (Use) << Main >>
 
User -> (Start)
User --> (Use)
MySql --> (Use)
@enduml
```
 
---
 
## Arrow Direction
 
By default links are vertical. Use a single dash for horizontal links, or inject `left`, `right`, `up`, `down` into the arrow:
 
```plantuml
@startuml
:user: --> (Use case 1)
:user: -> (Use case 2)
@enduml
```
 
```plantuml
@startuml
:user: -left-> (dummyLeft)
:user: -right-> (dummyRight)
:user: -up-> (dummyUp)
:user: -down-> (dummyDown)
@enduml
```
 
You can shorten direction keywords: `-l-`, `-r-`, `-u-`, `-d-` or even `-le-`, `-ri-`, `-do-`.
 
---
 
## Layout Direction
 
Default is top to bottom. Switch with `left to right direction` for better readability in most use case diagrams.
 
```plantuml
@startuml
left to right direction
user1 --> (Usecase 1)
user2 --> (Usecase 2)
@enduml
```
 
---
 
## Splitting Diagrams
 
Use `newpage` to split across multiple images or pages:
 
```plantuml
@startuml
:actor1: --> (Usecase1)
newpage
:actor2: --> (Usecase2)
@enduml
```
 
---
 
## Inline Arrow Style
 
Change color and style per arrow:
 
```plantuml
@startuml
actor foo
foo --> (bar) : normal
foo --> (bar1) #line:red;line.bold;text:red    : red bold
foo --> (bar2) #green;line.dashed;text:green   : green dashed
foo --> (bar3) #blue;line.dotted;text:blue     : blue dotted
@enduml
```
 
---
 
## Inline Element Style
 
Change color and style per element:
 
```plantuml
@startuml
actor a
actor b #pink;line:red;line.bold;text:red
usecase c #palegreen;line:green;line.dashed;text:green
usecase d #aliceblue;line:blue;line.dotted;text:blue
@enduml
```
 
---
 
## Business Use Cases
 
Add `/` after the keyword or closing parenthesis to mark as a Business Use Case / Business Actor:
 
```plantuml
@startuml
' Business Use Cases
(First usecase)/
(Another usecase)/ as (UC2)
usecase/ UC3
usecase/ (Last\nusecase) as UC4
 
' Business Actors
:First Actor:/
:Another\nactor:/ as Man2
actor/ Woman3
actor/ :Last actor: as Person1
@enduml
```
 
---
 
## Skinparam
 
```plantuml
skinparam usecase {
    BackgroundColor DarkSeaGreen
    BorderColor DarkSlateGray
 
    BackgroundColor<< Main >> YellowGreen
    BorderColor<< Main >> YellowGreen
 
    ArrowColor Olive
    ActorBorderColor black
    ActorFontName Courier
 
    ActorBackgroundColor<< Human >> Gold
}
```
 
---
 
## Full Example — E-Commerce System
 
```plantuml
@startuml ecommerce_usecase
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome
 
skinparam usecase {
    BackgroundColor #EAF3FC
    BorderColor #4A90D9
    ArrowColor #555555
    ActorBorderColor #4A90D9
}
 
actor Customer
actor Admin
actor :Payment\nGateway: as PG << External >>
 
rectangle "E-Commerce Platform" {
    usecase "Browse Products"    as UC1
    usecase "Add to Cart"        as UC2
    usecase "Checkout"           as UC3
    usecase "Process Payment"    as UC4 << Main >>
    usecase "Track Order"        as UC5
    usecase "Manage Catalog"     as UC6
    usecase "View Reports"       as UC7
    usecase "Apply Coupon"       as UC8
}
 
Customer --> UC1
Customer --> UC2
Customer --> UC3
Customer --> UC5
UC3 .> UC4 : include
UC3 .> UC8 : extends
UC4 --> PG
 
Admin --> UC6
Admin --> UC7
 
note right of UC4
    Delegates to external
    payment gateway
end note
 
note bottom of UC8
    Optional: only if
    coupon code is entered
end note
@enduml
```
