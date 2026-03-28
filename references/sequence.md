# Sequence Diagram Reference
 
Sequence diagrams model interactions between participants over time. PlantUML uses a text-to-graphic approach — the output closely mirrors the source, making edits fast and predictable.
 
---
 
## Basic Arrows
 
`->` sends a message between participants (auto-declared, no need to pre-define them).  
`-->` is a dashed arrow (typically used for responses or async).  
`<-` and `<--` are reverse arrows for readability (same visual result).
 
```plantuml
@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
 
Alice -> Bob: Another authentication Request
Alice <-- Bob: Another authentication Response
@enduml
```
 
---
 
## Participant Types
 
Participants are auto-declared on first use, but explicit declaration gives you control over order, alias, color, and shape.
 
Syntax: `<type> <label> as <alias>`
 
| Keyword | Shape |
|---|---|
| `participant` | Rectangle (default) |
| `actor` | Stick figure |
| `boundary` | Boundary symbol |
| `control` | Circle with arrow |
| `entity` | Circle |
| `database` | Cylinder |
| `collections` | Stacked rectangles |
| `queue` | Queue symbol |
 
```plantuml
@startuml
participant Participant as Foo
actor       Actor       as Foo1
boundary    Boundary    as Foo2
control     Control     as Foo3
entity      Entity      as Foo4
database    Database    as Foo5
collections Collections as Foo6
queue       Queue       as Foo7
Foo -> Foo1 : To actor
Foo -> Foo2 : To boundary
Foo -> Foo3 : To control
Foo -> Foo4 : To entity
Foo -> Foo5 : To database
Foo -> Foo6 : To collections
Foo -> Foo7 : To queue
@enduml
```
 
### Colors, aliases, and display order
 
```plantuml
@startuml
actor Bob #red
participant Alice
participant "I have a really\nlong name" as L #99FF99
 
Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Response
Bob -> L: Log transaction
@enduml
```
 
Use `order` to control display position:
 
```plantuml
@startuml
participant Last   order 30
participant Middle order 20
participant First  order 10
@enduml
```
 
### Multiline participant declaration
 
```plantuml
@startuml
participant Participant [
    =Title
    ----
    ""SubTitle""
]
participant Bob
Participant -> Bob
@enduml
```
 
### Participants with special characters
 
Use quotes and `as` for names with spaces, symbols, or punctuation:
 
```plantuml
@startuml
Alice -> "Bob()" : Hello
"Bob()" -> "This is very\nlong" as Long
Long --> "Bob()" : ok
@enduml
```
 
---
 
## Arrow Styles
 
### Direction and style variants
 
| Arrow | Effect |
|---|---|
| `->` | Solid, filled arrowhead |
| `-->` | Dashed line |
| `->>` | Thin arrowhead |
| `-\` | Top half of arrow only |
| `-/` | Bottom half of arrow only |
| `->x` | Lost message (X at end) |
| `->o` | Open circle at target |
| `<->` | Bidirectional |
| `o<->o` | Bidirectional with circles |
| `x<->x` | Bidirectional with X markers |
 
```plantuml
@startuml
Bob ->x Alice
Bob -> Alice
Bob ->> Alice
Bob -\ Alice
Bob \\- Alice
Bob //-- Alice
Bob ->o Alice
Bob o\\-- Alice
Bob <-> Alice
Bob <->o Alice
@enduml
```
 
### Individual arrow colors
 
```plantuml
@startuml
Bob -[#red]> Alice : hello
Alice -[#0000FF]-> Bob : ok
@enduml
```
 
### Slanted arrows
 
Use `(nn)` for slanted arrows, where `nn` is the pixel shift:
 
```plantuml
@startuml
A ->(10) B: text 10
B ->(10) A: text 10
@enduml
```
 
### Incoming and outgoing arrows (external)
 
Use `[` for left edge and `]` for right edge:
 
```plantuml
@startuml
[-> A: DoWork
activate A
A ->] : << createRequest >>
A <--] : RequestCreated
[<- A: Done
deactivate A
@enduml
```
 
Use `?` for short incoming/outgoing arrows:
 
```plantuml
@startuml
?-> Alice    : short incoming
Alice ->?    : short outgoing
[-> Bob      : from start
Alice -> Bob : normal
@enduml
```
 
---
 
## Actor Style
 
```plantuml
' Default stick figure
skinparam actorStyle default
 
' Detailed "awesome" figure
skinparam actorStyle awesome
 
' Hollow figure
skinparam actorStyle Hollow
```
 
---
 
## Message to Self
 
```plantuml
@startuml
Alice -> Alice: This is a signal to self.\nIt also demonstrates\nmultiline \ntext
@enduml
```
 
---
 
## Message Sequence Numbering
 
```plantuml
@startuml
autonumber
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
@enduml
```
 
Custom start, increment, and format:
 
```plantuml
@startuml
autonumber "<b>[000]"
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
 
autonumber 15 "<b>(<u>##</u>)"
Bob -> Alice : Another authentication Request
Bob <- Alice : Another authentication Response
 
autonumber 40 10 "<font color=red><b>Message 0  "
Bob -> Alice : Yet another authentication Request
Bob <- Alice : Yet another authentication Response
@enduml
```
 
Pause and resume numbering:
 
```plantuml
@startuml
autonumber 10 10 "<b>[000]"
Bob -> Alice : Authentication Request
Bob <- Alice : Authentication Response
 
autonumber stop
Bob -> Alice : (unnumbered)
 
autonumber resume "<font color=red><b>Message 0  "
Bob -> Alice : Resumed
Bob <- Alice : Response
@enduml
```
 
Multi-level numbering (`1.1.1` style), incrementing with `autonumber inc A` (first digit) or `inc B` (second):
 
```plantuml
@startuml
autonumber 1.1.1
Alice -> Bob: Request
Bob --> Alice: Response
 
autonumber inc A
Alice -> Bob: Another request
Bob --> Alice: Response
@enduml
```
 
Reference the current number with `%autonumber%`:
 
```plantuml
@startuml
autonumber 10
Alice -> Bob
note right : Current number is %autonumber%
Bob --> Alice: //Response %autonumber%//
@enduml
```
 
---
 
## Title, Header, Footer
 
```plantuml
@startuml
header Page Header
footer Page %page% of %lastpage%
title Example Title
 
Alice -> Bob : message 1
Alice -> Bob : message 2
@enduml
```
 
Rich title formatting:
 
```plantuml
@startuml
title __Simple__ **communication** example\non several lines
 
Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Response
@enduml
```
 
---
 
## Splitting Diagrams
 
Use `newpage` to split a diagram across multiple output pages (useful for long diagrams in Word/PDF):
 
```plantuml
@startuml
Alice -> Bob : message 1
Alice -> Bob : message 2
 
newpage
 
Alice -> Bob : message 3
Alice -> Bob : message 4
 
newpage A title for the\nlast page
 
Alice -> Bob : message 5
Alice -> Bob : message 6
@enduml
```
 
Use `ignore newpage` to render all pages as one (for previewing):
 
```plantuml
@startuml
ignore newpage
Alice -> Bob : message 1
newpage
Alice -> Bob : message 2
@enduml
```
 
---
 
## Grouping Messages
 
Group keywords: `alt/else`, `opt`, `loop`, `par`, `break`, `critical`, `group`
 
```plantuml
@startuml
Alice -> Bob: Authentication Request
 
alt successful case
    Bob -> Alice: Authentication Accepted
else some kind of failure
    Bob -> Alice: Authentication Failure
    group My own label
        Alice -> Log : Log attack start
        loop 1000 times
            Alice -> Bob: DNS Attack
        end
        Alice -> Log : Log attack end
    end
else Another type of failure
    Bob -> Alice: Please repeat
end
@enduml
```
 
### Group with secondary label
 
```plantuml
@startuml
Alice -> Bob: Authentication Request
Bob -> Alice: Authentication Failure
group My own label [Secondary label]
    Alice -> Log : Log attack start
    loop 1000 times
        Alice -> Bob: DNS Attack
    end
    Alice -> Log : Log attack end
end
@enduml
```
 
### Color a group
 
```plantuml
@startuml
Alice -> Bob: Authentication Request
alt#Gold #LightBlue Successful case
    Bob -> Alice: Authentication Accepted
else #Pink Failure
    Bob -> Alice: Authentication Rejected
end
@enduml
```
 
---
 
## Notes
 
### Notes on messages
 
```plantuml
@startuml
Alice -> Bob : hello
note left: this is a first note
 
Bob -> Alice : ok
note right: this is another note
 
Bob -> Bob : I am thinking
note left
    a note
    can also be defined
    on several lines
end note
@enduml
```
 
### Notes relative to participants
 
```plantuml
@startuml
participant Alice
participant Bob
note left of Alice #aqua
    This is displayed
    left of Alice.
end note
 
note right of Alice: This is displayed right of Alice.
note over Alice: This is displayed over Alice.
note over Alice, Bob #FFAAAA: This is displayed\n over Bob and Alice.
@enduml
```
 
### Note shapes
 
Use `hnote` (hexagonal) or `rnote` (rectangle) instead of the default speech-bubble style:
 
```plantuml
@startuml
caller -> server : conReq
hnote over caller : idle
caller <- server : conConf
rnote over server
    "r" as rectangle
    "h" as hexagon
endrnote
@enduml
```
 
### Note across all participants
 
```plantuml
@startuml
Alice -> Bob : m1
Bob -> Charlie : m2
note across: This note spans all participants
hnote across: Hexagonal note across all
@enduml
```
 
### Aligned notes (side by side)
 
Prefix the second note with `/` to align at the same level:
 
```plantuml
@startuml
note over Alice : initial state of Alice
/ note over Bob : initial state of Bob
Bob -> Alice : hello
@enduml
```
 
---
 
## Dividers, Delays, and Spacing
 
```plantuml
@startuml
== Initialization ==
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response
 
== Repetition ==
Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml
```
 
```plantuml
@startuml
Alice -> Bob: Request
...
Bob --> Alice: Response
...5 minutes later...
Bob --> Alice: Good Bye !
@enduml
```
 
Add vertical space with `|||` or `||nn||` (pixels):
 
```plantuml
@startuml
Alice -> Bob: message 1
Bob --> Alice: ok
|||
Alice -> Bob: message 2
||45||
Alice -> Bob: message 3
@enduml
```
 
---
 
## Lifeline Activation and Destruction
 
```plantuml
@startuml
participant User
 
User -> A: DoWork
activate A
 
A -> B: << createRequest >>
activate B
 
B -> C: DoWork
activate C
C --> B: WorkDone
destroy C
 
B --> A: RequestCreated
deactivate B
 
A -> User: Done
deactivate A
@enduml
```
 
### Nested activations with color
 
```plantuml
@startuml
participant User
 
User -> A: DoWork
activate A #FFBBBB
 
A -> A: Internal call
activate A #DarkSalmon
 
A -> B: << createRequest >>
activate B
 
B --> A: RequestCreated
deactivate B
deactivate A
A -> User: Done
deactivate A
@enduml
```
 
### Shortcut syntax
 
| Suffix | Meaning |
|---|---|
| `++` | Activate target |
| `--` | Deactivate source |
| `**` | Create instance |
| `!!` | Destroy instance |
 
```plantuml
@startuml
alice -> bob ++ : hello
bob -> bob ++ : self call
bob -> george ** : create
return done
return rc
bob -> george !! : delete
return success
@enduml
```
 
### Autoactivation
 
```plantuml
@startuml
autoactivate on
alice -> bob : hello
bob -> bob : self call
return rc
bob -> george ** : create
return done
@enduml
```
 
### return keyword
 
```plantuml
@startuml
Bob -> Alice : hello
activate Alice
Alice -> Alice : some action
return bye
@enduml
```
 
---
 
## Participant Creation
 
```plantuml
@startuml
Bob -> Alice : hello
 
create Other
Alice -> Other : new
 
create control String
Alice -> String
note right : You can also put notes!
 
Alice --> Bob : ok
@enduml
```
 
---
 
## Participants Box (grouping)
 
```plantuml
@startuml
box "Internal Service" #LightBlue
    participant Bob
    participant Alice
end box
participant Other
 
Bob -> Alice : hello
Alice -> Other : hello
@enduml
```
 
Nested boxes (requires `!pragma teoz true`):
 
```plantuml
@startuml
!pragma teoz true
box "Internal Service" #LightBlue
    participant Bob
    box "Subteam"
        participant Alice
        participant John
    end box
end box
participant Other
 
Bob -> Alice : hello
Alice -> John : hello
John -> Other : Hello
@enduml
```
 
---
 
## Reference
 
```plantuml
@startuml
participant Alice
actor Bob
 
ref over Alice, Bob : init
 
Alice -> Bob : hello
 
ref over Bob
    This can be on
    several lines
end ref
@enduml
```
 
---
 
## Parallel Messages (teoz)
 
```plantuml
@startuml
!pragma teoz true
Alice -> Bob : hello
& Bob -> Charlie : hi
@enduml
```
 
---
 
## Stereotypes and Spots
 
```plantuml
@startuml
participant "Famous Bob" as Bob << Generated >>
participant Alice << (C,#ADD1B2) Testable >>
 
Bob -> Alice: First message
@enduml
```
 
---
 
## Hide Footbox / Unlinked Participants
 
```plantuml
@startuml
hide footbox
Alice -> Bob : hello
@enduml
```
 
```plantuml
@startuml
hide unlinked
participant Alice
participant Bob
participant Carol
 
Alice -> Bob : hello
@enduml
```
 
---
 
## Text Wrapping and Alignment
 
```plantuml
@startuml
skinparam maxMessageSize 50
skinparam sequenceMessageAlign right
skinparam responseMessageBelowArrow true
 
participant a
participant b
a -> b : this is a very long message on several words
b -> a : ok
@enduml
```
 
---
 
## Skinparam Quick Reference
 
```plantuml
skinparam sequenceArrowThickness 2
skinparam roundcorner 20
skinparam maxmessagesize 60
skinparam lifelineStrategy solid   ' or nosolid (default)
skinparam style strictuml          ' UML-strict triangle arrowheads
skinparam actorStyle awesome       ' or hollow
 
skinparam sequence {
    ArrowColor DeepSkyBlue
    ActorBorderColor DeepSkyBlue
    LifeLineBorderColor blue
    LifeLineBackgroundColor #A9DCDF
    ParticipantBorderColor DeepSkyBlue
    ParticipantBackgroundColor DodgerBlue
    ParticipantFontName Impact
    ParticipantFontSize 17
    ParticipantFontColor #A9DCDF
    ActorBackgroundColor aqua
    ActorFontColor DeepSkyBlue
    ActorFontSize 17
}
```
 
---
 
## Full Example — REST Auth Flow
 
```plantuml
@startuml rest_auth_flow
skinparam defaultFontName Arial
skinparam shadowing false
skinparam sequenceArrowThickness 1.5
skinparam roundCorner 8
skinparam lifelineStrategy solid
 
hide footbox
 
box "Client Side" #EAF3FC
    actor Client
end box
 
box "Backend" #F0FFF0
    participant "API Gateway" as GW
    participant "Auth Service" as Auth
    database "Token Store" as Store
end box
 
== Authentication ==
 
autonumber
 
Client -> GW : GET /resource\n[Authorization: Bearer <token>]
activate GW
 
GW -> Auth : validateToken(token)
activate Auth
Auth -> Store : lookup(token)
Store --> Auth : token metadata
 
alt#Gold #LightGreen token valid
    Auth --> GW : { userId, roles }
    deactivate Auth
    GW --> Client : 200 OK { data }
else #Pink token expired or invalid
    Auth --> GW : 401 Expired
    deactivate Auth
    GW --> Client : 401 Unauthorized
end
 
deactivate GW
@enduml
```
