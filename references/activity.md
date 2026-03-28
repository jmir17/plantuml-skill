
# Activity Diagram Reference (New Syntax)
 
The new syntax requires no Graphviz installation and is easier to maintain. Always use this syntax — the old one is deprecated.
 
---
 
## Simple Actions
 
Actions start with `:` and end with `;`. They link implicitly in definition order. Creole formatting is supported.
 
```plantuml
@startuml
:Hello world;
:This is defined on
several **lines**;
@enduml
```
 
### List-style actions
 
```plantuml
@startuml
- Action 1
- Action 2
- Action 3
@enduml
```
 
```plantuml
@startuml
* Action 1
** Sub-Action 1.1
** Sub-Action 1.2
*** Sub-Action 1.2.1
* Action 2
@enduml
```
 
---
 
## Start / Stop / End
 
```plantuml
@startuml
start
:Hello world;
:This is defined on
several **lines**;
stop
@enduml
```
 
Use `end` as an alternative to `stop`.
 
---
 
## Conditional — if / then / else / endif
 
Three equivalent syntaxes:
 
```plantuml
@startuml
start
if (Graphviz installed?) then (yes)
  :process all\ndiagrams;
else (no)
  :process only
  __sequence__ and __activity__ diagrams;
endif
stop
@enduml
```
 
```plantuml
' is (...) syntax
if (color?) is (<color:red>red) then
  :print red;
else
  :print not red;
endif
```
 
```plantuml
' equals (...) syntax
if (counter?) equals (5) then
  :print 5;
else
  :print not 5;
endif
```
 
### Multiple branches — elseif (horizontal by default)
 
```plantuml
@startuml
start
if (condition A) then (yes)
  :Text 1;
elseif (condition B) then (yes)
  :Text 2;
  stop
(no) elseif (condition C) then (yes)
  :Text 3;
(no) elseif (condition D) then (yes)
  :Text 4;
else (nothing)
  :Text else;
endif
stop
@enduml
```
 
### Vertical mode for elseif
 
```plantuml
@startuml
!pragma useVerticalIf on
start
if (condition A) then (yes)
  :Text 1;
elseif (condition B) then (yes)
  :Text 2;
  stop
elseif (condition C) then (yes)
  :Text 3;
else (nothing)
  :Text else;
endif
stop
@enduml
```
 
---
 
## Switch / Case / Endswitch
 
```plantuml
@startuml
start
switch (test?)
case ( condition A )
  :Text 1;
case ( condition B )
  :Text 2;
case ( condition C )
  :Text 3;
endswitch
stop
@enduml
```
 
---
 
## kill and detach
 
Use `kill` or `detach` to terminate a branch without reaching `stop`:
 
```plantuml
@startuml
if (condition?) then
  :error; <<#pink>>
  kill
endif
:action; <<#palegreen>>
@enduml
```
 
```plantuml
@startuml
if (condition?) then
  :error; <<#pink>>
  detach
endif
:action; <<#palegreen>>
@enduml
```
 
---
 
## Repeat Loop
 
```plantuml
@startuml
start
repeat
  :read data;
  :generate diagrams;
repeat while (more data?) is (yes) not (no)
stop
@enduml
```
 
### With starting label and backward action
 
```plantuml
@startuml
start
repeat :foo as starting label;
  :read data;
  :generate diagrams;
backward: This is backward;
repeat while (more data?) is (yes)
->no;
stop
@enduml
```
 
### Break from repeat loop
 
```plantuml
@startuml
start
repeat
  :Test something;
    if (Something went wrong?) then (no)
      :OK; <<#palegreen>>
      break
    endif
    ->NOK;
    :Alert "Error with long text";
repeat while (Something went wrong?) is (yes) not (no)
->//merged step//;
:Alert "Success";
stop
@enduml
```
 
---
 
## While Loop
 
```plantuml
@startuml
start
while (data available?)
  :read data;
  :generate diagrams;
endwhile
stop
@enduml
```
 
### With exit label
 
```plantuml
@startuml
while (check filesize ?) is (not empty)
  :read file;
endwhile (empty)
:close file;
@enduml
```
 
### With backward action
 
```plantuml
@startuml
while (check filesize ?) is (not empty)
  :read file;
  backward: log;
endwhile (empty)
:close file;
@enduml
```
 
### Infinite while loop (with hidden arrow)
 
```plantuml
@startuml
:Step 1;
if (condition1) then
  while (loop forever)
    :Step 2;
  endwhile
  -[hidden]->
  detach
else
  :end normally;
  stop
endif
@enduml
```
 
---
 
## Parallel Processing — fork
 
```plantuml
@startuml
start
fork
  :action 1;
fork again
  :action 2;
end fork
stop
@enduml
```
 
### end merge (synchronizes branches)
 
```plantuml
@startuml
start
fork
  :action 1;
fork again
  :action 2;
fork again
  :action 3;
end merge
stop
@enduml
```
 
### UML joinspec label on end fork
 
```plantuml
@startuml
start
fork
  :action A;
fork again
  :action B;
end fork {or}
stop
@enduml
```
 
```plantuml
@startuml
start
fork
  :action A;
fork again
  :action B;
end fork {and}
stop
@enduml
```
 
---
 
## Split Processing
 
```plantuml
@startuml
start
split
   :A;
split again
   :B;
split again
   :C;
end split
:D;
end
@enduml
```
 
### Input split (multi-start, using hidden arrows)
 
```plantuml
@startuml
split
   -[hidden]->
   :A;
split again
   -[hidden]->
   :B;
split again
   -[hidden]->
   :C;
end split
:D;
@enduml
```
 
### Output split (multi-end, using kill/detach)
 
```plantuml
@startuml
start
split
   :A;
   kill
split again
   :B;
   detach
split again
   :C;
   kill
end split
@enduml
```
 
---
 
## Notes
 
```plantuml
@startuml
start
:foo1;
floating note left: This is a note
:foo2;
note right
  This note is on several
  //lines// and can
  contain <b>HTML</b>
  ====
  * Calling the method ""foo()"" is prohibited
end note
stop
@enduml
```
 
Note on backward action:
 
```plantuml
@startuml
start
repeat :Enter data;
:Submit;
backward :Warning;
note right: Note
repeat while (Valid?) is (No) not (Yes)
stop
@enduml
```
 
Note on partition:
 
```plantuml
@startuml
start
partition "**process** HelloWorld" {
    note
        This is my note
        ----
        //Creole test//
    end note
    :Ready;
    :HelloWorld(i); <<output>>
    :Hello-Sent;
}
@enduml
```
 
---
 
## Colors
 
Inline color with `<<#Color>>` stereotype:
 
```plantuml
@startuml
start
:starting progress;
:reading configuration files; <<#HotPink>>
:ending of the process; <<#AAAAAA>>
@enduml
```
 
Gradient color:
 
```plantuml
@startuml
start
partition #red/white testPartition {
    :testActivity; <<#blue\green>>
}
@enduml
```
 
---
 
## Arrows
 
### Labeled and colored arrows
 
```plantuml
@startuml
:foo1;
-> You can put text on arrows;
if (test) then
  -[#blue]->
  :foo2;
  -[#green,dashed]-> The text can
  also be on several lines;
  :foo3;
else
  -[#black,dotted]->
  :foo4;
endif
-[#gray,bold]->
:foo5;
@enduml
```
 
### Lines without arrowheads
 
```plantuml
skinparam ArrowHeadColor none
```
 
### Simple colored arrow with link keyword
 
```plantuml
@startuml
:a;
link #blue
:b;
@enduml
```
 
### Multiple colored arrows
 
```plantuml
@startuml
skinparam colorArrowSeparationSpace 1
start
-[#red;#green;#orange;#blue]->
:first step;
stop
@enduml
```
 
---
 
## Connectors (Circles)
 
Use `(label)` to define a connector — useful for jumping between parts of a diagram:
 
```plantuml
@startuml
start
:Some activity;
(A)
detach
(A)
:Other activity;
@enduml
```
 
### Colored connectors
 
```plantuml
@startuml
start
:Before connector;
#blue:(B)
:After blue connector;
#green:(G)
stop
@enduml
```
 
### Styled connectors
 
```plantuml
@startuml
<style>
circle {
  BackgroundColor palegreen
  LineColor green
  LineThickness 2
}
</style>
(1)
:a;
(A)
@enduml
```
 
---
 
## Grouping: group, partition, package, rectangle, card
 
All five keywords create visual groupings. Use `floating note` to annotate them.
 
```plantuml
@startuml
start
partition #lightGreen "Input Interface" {
    :read config file;
    :init internal variable;
}
partition Running {
    :wait for user interaction;
    :print information;
}
stop
@enduml
```
 
```plantuml
@startuml
start
group Group          { :Activity; }
floating note: Note on Group
 
partition Partition   { :Activity; }
floating note: Note on Partition
 
package Package       { :Activity; }
floating note: Note on Package
 
rectangle Rectangle   { :Activity; }
floating note: Note on Rectangle
 
card Card             { :Activity; }
floating note: Note on Card
end
@enduml
```
 
Partition with a hyperlink:
 
```plantuml
@startuml
start
partition "[[http://plantuml.com partition_name]]" {
    :read doc. on [[http://plantuml.com plantuml_website]];
    :test diagram;
}
end
@enduml
```
 
---
 
## Swimlanes
 
Use `|LaneName|` to define swimlanes. Optionally set color with `|#Color|LaneName|`.
 
```plantuml
@startuml
|Swimlane1|
start
:foo1;
|#AntiqueWhite|Swimlane2|
:foo2;
:foo3;
|Swimlane1|
:foo4;
|Swimlane2|
:foo5;
stop
@enduml
```
 
### Swimlanes with conditionals
 
```plantuml
@startuml
|#pink|Actor_For_red|
start
if (color?) is (red) then
  :**action red**; <<#pink>>
  :foo1;
else (not red)
|#lightgray|Actor_For_no_red|
  :**action not red**; <<#lightgray>>
  :foo2;
endif
|Next_Actor|
:foo3; <<#lightblue>>
|Final_Actor|
:foo5; <<#palegreen>>
stop
@enduml
```
 
### Swimlane aliases
 
Syntax: `|[#color|]alias| Title`
 
```plantuml
@startuml
|#palegreen|f| fisherman
|c| cook
|#gold|e| eater
|f|
start
:go fish;
|c|
:fry fish;
|e|
:eat fish;
stop
@enduml
```
 
---
 
## Goto and Label (Experimental)
 
```plantuml
@startuml
start
if (Test Question?) then (yes)
  label lab
  :shared;
else (no)
  if (Second Test?) then (yes)
    goto lab
  else
    :nonShared;
  endif
endif
:merge;
@enduml
```
 
---
 
## SDL Shapes (via stereotype)
 
| Name | Stereotype |
|---|---|
| Input | `<<input>>` |
| Output | `<<output>>` |
| Procedure | `<<procedure>>` |
| Load | `<<load>>` |
| Save | `<<save>>` |
| Continuous | `<<continuous>>` |
| Task | `<<task>>` |
 
```plantuml
@startuml
start
:input; <<input>>
:output; <<output>>
:procedure; <<procedure>>
:load; <<load>>
:save; <<save>>
:continuous; <<continuous>>
:task; <<task>>
end
@enduml
```
 
---
 
## UML Shapes (via stereotype)
 
| Name | Stereotype |
|---|---|
| ObjectNode | `<<object>>` |
| ObjectNode typed by signal | `<<objectSignal>>` |
| AcceptEventAction | `<<acceptEvent>>` |
| AcceptEventAction with TimeEvent | `<<timeEvent>>` |
| SendSignalAction / SendObjectAction | `<<sendSignal>>` |
| Trigger | `<<trigger>>` |
 
```plantuml
@startuml
:action;
:object; <<object>>
:Signal; <<objectSignal>>
:Accept event; <<acceptEvent>>
:Send signal; <<sendSignal>>
:Time trigger; <<timeEvent>>
:Trigger; <<trigger>>
@enduml
```
 
---
 
## Emoji as Action
 
```plantuml
@startuml
while (<:cloud_with_rain:>)
  :<:umbrella:>; <<icon>>
endwhile
-<<icon>><:closed_umbrella:>
@enduml
```
 
---
 
## Condition Style
 
```plantuml
' Default: inside
skinparam conditionStyle inside
 
' Diamond only
skinparam conditionStyle diamond
 
' Label inside diamond
skinparam conditionStyle InsideDiamond
' Alias:
skinparam conditionStyle foo1
```
 
## Condition End Style
 
```plantuml
' Default: diamond join
skinparam ConditionEndStyle diamond
 
' Horizontal line join
skinparam ConditionEndStyle hline
```
 
---
 
## Creole and HTML Formatting in Actions
 
```plantuml
@startuml
:Creole:
  bold: **bold**
  italics: //italics//
  monospaced: ""monospaced""
  stricken-out: --stricken-out--
  underlined: __underlined__
  wave: ~~wave~~;
:HTML Creole:
  bold: <b>bold
  italics: <i>italics
  stroked: <s>stroked
  underlined: <u>underlined
  blue: <color:blue>Blue
  big: <size:20>big;
@enduml
```
 
---
 
## Global Style Block
 
```plantuml
@startuml
<style>
activityDiagram {
  BackgroundColor #33668E
  BorderColor #33668E
  FontColor #888
  FontName arial
 
  diamond {
    BackgroundColor #ccf
    LineColor #00FF00
    FontColor green
    FontSize 15
  }
  arrow {
    FontColor gold
    FontSize 15
  }
  partition {
    LineColor red
    FontColor green
    RoundCorner 10
    BackgroundColor PeachPuff
  }
  note {
    FontColor Blue
    LineColor Navy
    BackgroundColor #ccf
  }
}
document {
  BackgroundColor transparent
}
</style>
start
:init;
-> test of color;
if (color?) is (<color:red>red) then
  :print red;
else
  :print not red;
  note right: no color
endif
partition End {
  :end;
}
-> this is the end;
end
@enduml
```
 
---
 
## Full Example — Web Request Lifecycle
 
```plantuml
@startuml web_request
skinparam conditionStyle InsideDiamond
skinparam ConditionEndStyle hline
 
start
:ClickServlet.handleRequest();
:new page;
if (Page.onSecurityCheck) then (true)
  :Page.onInit();
  if (isForward?) then (no)
    :Process controls;
    if (continue processing?) then (no)
      stop
    endif
    if (isPost?) then (yes)
      :Page.onPost();
    else (no)
      :Page.onGet();
    endif
    :Page.onRender();
  endif
else (false)
endif
 
if (do redirect?) then (yes)
  :redirect process;
else
  if (do forward?) then (yes)
    :Forward request;
  else (no)
    :Render page template;
  endif
endif
stop
@enduml
```
 
---
 
## Full Example — Order Processing with Swimlanes
 
```plantuml
@startuml order_swimlanes
skinparam ConditionEndStyle hline
 
|#EAF3FC|Customer|
start
:Place order;
 
|#F0FFF0|Order Service|
:Validate order;
:Reserve stock;
if (Stock available?) then (no)
  |Customer|
  :Notify out of stock;
  stop
else (yes)
endif
 
|#FFF9E6|Payment Service|
:Process payment;
if (Payment OK?) then (yes)
 
  |Order Service|
  :Confirm order;
 
  |#FFE4E1|Warehouse|
  fork
    :Pick items;
  fork again
    :Print label;
  end fork
  :Pack and ship;
 
  |Customer|
  :Receive shipping notification;
  stop
 
else (no)
  |Order Service|
  :Cancel order;
  :Release stock;
 
  |Customer|
  :Notify payment failure;
  stop
endif
@enduml
```
