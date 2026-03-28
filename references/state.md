# State Diagram Reference
 
State diagrams represent the various states a system or object can be in, and the transitions between those states. They model dynamic behavior and system life cycles.
 
---
 
## Simple State
 
Use `[*]` for start and end points. Use `-->` for transitions. Add descriptions with `:`.
 
```plantuml
@startuml
[*] --> State1
State1 --> [*]
State1 : this is a string
State1 : this is another string
 
State1 -> State2
State2 --> [*]
@enduml
```
 
### Render states as plain boxes
 
```plantuml
@startuml
hide empty description
[*] --> State1
State1 --> [*]
State1 : this is a string
State1 : this is another string
 
State1 -> State2
State2 --> [*]
@enduml
```
 
---
 
## Long State Names and Aliases
 
Use `state "Long Name" as alias` or `state alias as "Long Name"` for display names with spaces:
 
```plantuml
@startuml
state alias1 : ""state alias1""
state "alias2" : ""state "alias2"""
state "long name" as alias3 : ""state "long name" as alias3""
state alias4 as "long name" : ""state alias4 as "long name"""
 
alias1 -> alias2
alias2 -> alias3
alias3 -> alias4
@enduml
```
 
---
 
## Composite States
 
Define substates using `state Name { ... }` blocks. They can be nested.
 
```plantuml
@startuml
[*] --> NotShooting
 
state NotShooting {
  [*] --> Idle
  Idle --> Configuring : EvConfig
  Configuring --> Idle : EvConfig
}
 
state Configuring {
  [*] --> NewValueSelection
  NewValueSelection --> NewValuePreview : EvNewValue
  NewValuePreview --> NewValueSelection : EvNewValueRejected
  NewValuePreview --> NewValueSelection : EvNewValueSaved
 
  state NewValuePreview {
     State1 -> State2
  }
}
@enduml
```
 
### Sub-state to sub-state transitions
 
```plantuml
@startuml
state A {
  state X {}
  state Y {}
}
 
state B {
  state Z {}
}
 
X --> Z
Z --> Y
@enduml
```
 
---
 
## State Descriptions
 
```plantuml
@startuml
hide empty description
 
state s0
 
state "This is the State 1" as s1 {
  s1: State description
  state s2
  state s3 : long description
  state s4
  s4: long description
}
 
[*] -> s0
s0 --> s2
s2 -> s3
s3 -> s4
@enduml
```
 
---
 
## History — [H] and [H*]
 
Use `[H]` for shallow history and `[H*]` for deep history of a substate:
 
```plantuml
@startuml
[*] -> State1
State1 --> State2 : Succeeded
State1 --> [*] : Aborted
State2 --> State3 : Succeeded
State2 --> [*] : Aborted
state State3 {
  state "Accumulate Enough Data" as long1
  long1 : Just a test
  [*] --> long1
  long1 --> long1 : New Data
  long1 --> ProcessData : Enough Data
  State2 --> [H]: Resume
}
State3 --> State2 : Pause
State2 --> State3[H*]: DeepResume
State3 --> State3 : Failed
State3 --> [*] : Succeeded / Save Result
State3 --> [*] : Aborted
@enduml
```
 
---
 
## Fork and Join
 
Use `<<fork>>` and `<<join>>` stereotypes:
 
```plantuml
@startuml
state fork_state <<fork>>
[*] --> fork_state
fork_state --> State2
fork_state --> State3
 
state join_state <<join>>
State2 --> join_state
State3 --> join_state
join_state --> State4
State4 --> [*]
@enduml
```
 
---
 
## Concurrent States
 
Divide a composite state into concurrent regions using `--` (horizontal) or `||` (vertical):
 
### Horizontal separator `--`
 
```plantuml
@startuml
[*] --> Active
 
state Active {
  [*] -> NumLockOff
  NumLockOff --> NumLockOn : EvNumLockPressed
  NumLockOn --> NumLockOff : EvNumLockPressed
  --
  [*] -> CapsLockOff
  CapsLockOff --> CapsLockOn : EvCapsLockPressed
  CapsLockOn --> CapsLockOff : EvCapsLockPressed
  --
  [*] -> ScrollLockOff
  ScrollLockOff --> ScrollLockOn : EvScrollLockPressed
  ScrollLockOn --> ScrollLockOff : EvScrollLockPressed
}
@enduml
```
 
### Vertical separator `||`
 
```plantuml
@startuml
[*] --> Active
 
state Active {
  [*] -> NumLockOff
  NumLockOff --> NumLockOn : EvNumLockPressed
  NumLockOn --> NumLockOff : EvNumLockPressed
  ||
  [*] -> CapsLockOff
  CapsLockOff --> CapsLockOn : EvCapsLockPressed
  CapsLockOn --> CapsLockOff : EvCapsLockPressed
}
@enduml
```
 
---
 
## Conditional — <<choice>>
 
```plantuml
@startuml
state "Req(Id)" as ReqId <<sdlreceive>>
state "Minor(Id)" as MinorId
state "Major(Id)" as MajorId
 
state c <<choice>>
 
Idle --> ReqId
ReqId --> c
c --> MinorId : [Id <= 10]
c --> MajorId : [Id > 10]
@enduml
```
 
---
 
## All Stereotypes Reference
 
| Stereotype | Purpose |
|---|---|
| `<<start>>` | Explicit start state |
| `<<end>>` | Explicit end state |
| `<<choice>>` | Conditional branch (diamond) |
| `<<fork>>` | Parallel split |
| `<<join>>` | Parallel merge |
| `<<history>>` | Shallow history `[H]` |
| `<<history*>>` | Deep history `[H*]` |
| `<<entryPoint>>` | Entry point on composite state |
| `<<exitPoint>>` | Exit point on composite state |
| `<<inputPin>>` | Input pin |
| `<<outputPin>>` | Output pin |
| `<<expansionInput>>` | Expansion input |
| `<<expansionOutput>>` | Expansion output |
| `<<sdlreceive>>` | SDL receive shape |
 
### Full stereotype example
 
```plantuml
@startuml
state start1  <<start>>
state choice1 <<choice>>
state fork1   <<fork>>
state join2   <<join>>
state end3    <<end>>
 
[*]     --> choice1 : from start\nto choice
start1  --> choice1 : from start stereo\nto choice
 
choice1 --> fork1   : from choice\nto fork
choice1 --> join2   : from choice\nto join
choice1 --> end3    : from choice\nto end stereo
 
fork1   ---> State1 : from fork\nto state
fork1   --> State2  : from fork\nto state
 
State2  --> join2   : from state\nto join
State1  --> [*]     : from state\nto end
 
join2   --> [*]     : from join\nto end
@enduml
```
 
---
 
## Entry / Exit Points and Pins
 
### entryPoint / exitPoint
 
```plantuml
@startuml
state Somp {
  state entry1 <<entryPoint>>
  state entry2 <<entryPoint>>
  state sin
  state exitA <<exitPoint>>
 
  entry1 --> sin
  entry2 -> sin
  sin -> sin2
  sin2 --> exitA
}
 
[*] --> entry1
exitA --> Foo
Foo1 -> entry2
@enduml
```
 
### inputPin / outputPin
 
```plantuml
@startuml
state Somp {
  state entry1 <<inputPin>>
  state entry2 <<inputPin>>
  state sin
  state exitA <<outputPin>>
 
  entry1 --> sin
  entry2 -> sin
  sin -> sin2
  sin2 --> exitA
}
 
[*] --> entry1
exitA --> Foo
Foo1 -> entry2
@enduml
```
 
### expansionInput / expansionOutput
 
```plantuml
@startuml
state Somp {
  state entry1 <<expansionInput>>
  state entry2 <<expansionInput>>
  state sin
  state exitA <<expansionOutput>>
 
  entry1 --> sin
  entry2 -> sin
  sin -> sin2
  sin2 --> exitA
}
 
[*] --> entry1
exitA --> Foo
Foo1 -> entry2
@enduml
```
 
---
 
## Arrow Direction
 
| Syntax | Direction |
|---|---|
| `-->` or `-down->` | Down (default) |
| `->` or `-right->` | Right |
| `-left->` | Left |
| `-up->` | Up |
 
Shorten with first char: `-d-`, `-r-`, `-l-`, `-u-` or two chars `-do-`, `-ri-`.
 
```plantuml
@startuml
[*] -up-> First
First -right-> Second
Second --> Third
Third -left-> Last
@enduml
```
 
---
 
## Line Color and Style
 
```plantuml
@startuml
State S1
State S2
S1 -[#DD00AA]-> S2
S1 -left[#yellow]-> S3
S1 -up[#red,dashed]-> S4
S1 -right[dotted,#blue]-> S5
 
X1 -[dashed]-> X2
Z1 -[dotted]-> Z2
Y1 -[#blue,bold]-> Y2
@enduml
```
 
---
 
## Arrow Head and Tail Variants
 
```plantuml
@startuml
state a
a -> b  : ->
c x-> d : x->
e ->o f : ->o
g x->o h : x->o
@enduml
```
 
---
 
## Notes
 
### Notes on states
 
```plantuml
@startuml
[*] --> Active
Active --> Inactive
 
note left of Active : this is a short\nnote
 
note right of Inactive
  A note can also
  be defined on
  several lines
end note
@enduml
```
 
### Notes on start / end states
 
```plantuml
@startuml
state start <<start>>
start -> A
note left of start : this is a short note on start
 
state end <<end>>
A -> end
 
note right of end
  note
  on end
end note
@enduml
```
 
### Floating note
 
```plantuml
@startuml
state foo
note "This is a floating note" as N1
@enduml
```
 
### Note on link (transition)
 
```plantuml
@startuml
[*] -> State1
State1 --> State2
note on link
  this is a state-transition note
end note
@enduml
```
 
### Note on composite state
 
```plantuml
@startuml
[*] --> NotShooting
 
state "Not Shooting State" as NotShooting {
  state "Idle mode" as Idle
  state "Configuring mode" as Configuring
  [*] --> Idle
  Idle --> Configuring : EvConfig
  Configuring --> Idle : EvConfig
}
 
note right of NotShooting : This is a note on a composite state
@enduml
```
 
---
 
## Inline State Colors
 
```plantuml
@startuml
state CurrentSite #pink {
    state HardwareSetup #lightblue {
       state Site #brown
        Site -[hidden]-> Controller
        Controller -[hidden]-> Devices
    }
    state PresentationSetup {
        Groups -[hidden]-> PlansAndGraphics
    }
    state Trends #FFFF77
    state Schedule #magenta
    state AlarmSupression
}
@enduml
```
 
---
 
## Inline State Style
 
Two notations — `#color ##[style]color` (background then border):
 
```plantuml
@startuml
state FooGradient #red-green ##00FFFF
state FooDashed #red|green ##[dashed]blue {}
state FooDotted ##[dotted]blue {}
state FooBold ##[bold] {}
state Foo1 ##[dotted]green {
  state inner1 ##[dotted]yellow
}
state Foo2 ##[bold]green {
  state inner2 ##[dotted]yellow
}
inner1 -> inner2
@enduml
```
 
Or `#color;line:color;line.[bold|dashed|dotted]`:
 
```plantuml
@startuml
state s1 : s1 description
state s2 #pink;line:red;line.bold;text:red         : s2 description
state s3 #palegreen;line:green;line.dashed;text:green : s3 description
state s4 #aliceblue;line:blue;line.dotted;text:blue   : s4 description
@enduml
```
 
---
 
## Skinparam
 
```plantuml
skinparam backgroundColor LightYellow
skinparam state {
  StartColor MediumBlue
  EndColor Red
  BackgroundColor Peru
  BackgroundColor<<Warning>> Olive
  BorderColor Gray
  FontName Impact
}
```
 
Full attribute reference:
 
```plantuml
skinparam State {
  AttributeFontColor blue
  AttributeFontName serif
  AttributeFontSize  9
  AttributeFontStyle italic
  BackgroundColor palegreen
  BorderColor violet
  EndColor gold
  FontColor red
  FontName Sanserif
  FontSize 15
  FontStyle bold
  StartColor silver
}
```
 
---
 
## Global Style Block
 
```plantuml
@startuml
<style>
stateDiagram {
  BackgroundColor Peru
  FontName Impact
  FontColor Red
  arrow {
    FontSize 13
    LineColor Blue
  }
}
</style>
 
[*] --> NotShooting
 
state "Not Shooting State" as NotShooting {
  state "Idle mode" as Idle
  state "Configuring mode" as Configuring
  [*] --> Idle
  Idle --> Configuring : EvConfig
  Configuring --> Idle : EvConfig
}
 
NotShooting --> [*]
@enduml
```
 
### Style for diamond (choice) nodes
 
```plantuml
@startuml
<style>
diamond {
  BackgroundColor #palegreen
  LineColor #green
  LineThickness 2.5
}
</style>
state state1
state state2
state choice1 <<choice>>
state end3    <<end>>
 
state1  --> choice1 : 1
choice1 --> state2  : 2
choice1 --> end3    : 3
@enduml
```
 
### Style for nested state body
 
```plantuml
@startuml
<style>
.foo {
  state, stateBody {
    BackGroundColor lightblue;
  }
}
</style>
 
state MainState <<foo>> {
  state SubA
}
@enduml
```
 
---
 
## Full Example — Order State Machine
 
```plantuml
@startuml order_states
skinparam state {
  BackgroundColor #F8F9FA
  BorderColor #AAAAAA
  StartColor #4A90D9
  EndColor #E74C3C
  BackgroundColor<<Error>> #FFE4E1
  BorderColor<<Error>> #E74C3C
}
 
[*] --> Draft
 
Draft --> Submitted : submit()
note on link
  Validates all fields
  before transitioning
end note
 
Submitted --> Processing : payment_ok
Submitted --> Cancelled <<Error>> : payment_failed
 
state Processing {
  [*] --> Reserving
  Reserving --> Packing : stock_reserved
  Packing --> ReadyToShip : packed
}
 
Processing --> Shipped : dispatched
Processing --> Cancelled <<Error>> : warehouse_error
 
Shipped --> Delivered : carrier_confirmed
Shipped --> Returned : customer_requested
 
state Returned {
  [*] --> Inspecting
  Inspecting --> Refunding : approved
  Inspecting --> Disposed : rejected
}
 
Delivered --> [*]
Cancelled --> [*]
Returned --> [*]
 
note right of Processing : Stock reserved\nand payment captured
note left of Returned : Triggers refund\nor disposal workflow
@enduml
```
