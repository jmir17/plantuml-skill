
# MindMap Diagram Reference
 
MindMap diagrams are visual representations of information where central ideas branch into related topics. PlantUML uses `@startmindmap` / `@endmindmap` instead of `@startuml` / `@enduml`.
 
---
 
## Syntax Styles
 
PlantUML supports three equivalent syntaxes. Choose the one that fits your workflow.
 
### OrgMode syntax (recommended)
 
Use `*` for the root and `**`, `***`, etc. for depth. Right side by default.
 
```plantuml
@startmindmap
* Debian
** Ubuntu
*** Linux Mint
*** Kubuntu
*** Lubuntu
*** KDE Neon
** LMDE
** SolydXK
** SteamOS
** Raspbian with a very long name
*** <s>Raspmbc</s> => OSMC
*** <s>Raspyfi</s> => Volumio
@endmindmap
```
 
### Markdown syntax
 
Use `#` for headings or indented `*` lists (tab-indented):
 
```plantuml
@startmindmap
# root node
## some first level node
### second level node
### another second level node
## another first level node
@endmindmap
```
 
```plantuml
@startmindmap
* root node
	* some first level node
		* second level node
		* another second level node
	* another first level node
@endmindmap
```
 
### Arithmetic notation (left/right control)
 
Use `+` for right side and `-` for left side:
 
```plantuml
@startmindmap
+ OS
++ Ubuntu
+++ Linux Mint
+++ Kubuntu
++ LMDE
++ SteamOS
-- Windows 95
-- Windows 98
--- Windows 10
@endmindmap
```
 
---
 
## Left / Right Side Split
 
Use the `left side` keyword (on its own line) to split a diagram between right and left branches:
 
```plantuml
@startmindmap
* count
** 100
*** 101
*** 102
** 200
 
left side
 
** A
*** AA
*** AB
** B
@endmindmap
```
 
---
 
## Multiline Nodes
 
Use `:` to open and `;` to close a multiline node:
 
```plantuml
@startmindmap
* Class Templates
**:Example 1
<code>
template <typename T>
class cname {
  void f1();
}
</code>
;
**:Example 2
<code>
other template <typename T>
class cname { ... }
</code>
;
@endmindmap
```
 
Multiline works with arithmetic notation too:
 
```plantuml
@startmindmap
+ root
**:right_1.1
right_1.2;
++ right_2
 
left side
 
-- left_1
-- left_2
**:left_3.1
left_3.2;
@endmindmap
```
 
---
 
## Multiple Root Nodes
 
```plantuml
@startmindmap
* Root 1
** Foo
** Bar
* Root 2
** Lorem
** Ipsum
@endmindmap
```
 
---
 
## Colors
 
### Inline color — `[#color]` after `*` or `+`/`-`
 
```plantuml
@startmindmap
*[#Orange] Colors
**[#lightgreen] Green
**[#FFBBCC] Rose
**[#lightblue] Blue
@endmindmap
```
 
With arithmetic notation:
 
```plantuml
@startmindmap
+[#Orange] Colors
++[#lightgreen] Green
++[#FFBBCC] Rose
--[#lightblue] Blue
@endmindmap
```
 
### Style color — via CSS class and `<<stereotype>>`
 
```plantuml
@startmindmap
<style>
mindmapDiagram {
  .green {
    BackgroundColor lightgreen
  }
  .rose {
    BackgroundColor #FFBBCC
  }
  .blue {
    BackgroundColor lightblue
  }
}
</style>
* Colors
** Green <<green>>
** Rose <<rose>>
** Blue <<blue>>
@endmindmap
```
 
### Apply style to an entire branch (all descendants)
 
```plantuml
@startmindmap
<style>
mindmapDiagram {
  .myStyle * {
    BackgroundColor lightgreen
  }
}
</style>
+ root
++ b1 <<myStyle>>
+++ b11
+++ b12
++ b2
@endmindmap
```
 
---
 
## Removing the Box
 
Append `_` to remove the box border from a node:
 
```plantuml
@startmindmap
* root node
** some first level node
***_ second level node
***_ another second level node
***_ foo
***_ bar
**_ another first level node
@endmindmap
```
 
Works with arithmetic notation too:
 
```plantuml
@startmindmap
+ root node
++ some first level node
+++_ second level node
+++_ another second level node
++_ another first level node
-- some right level node
--_ another right level node
@endmindmap
```
 
---
 
## Diagram Orientation
 
Default is `left to right direction`. Available options:
 
```plantuml
' Left to right (default)
@startmindmap
* 1
** 2
*** 4
** 3
*** 6
@endmindmap
```
 
```plantuml
' Top to bottom
@startmindmap
top to bottom direction
* 1
** 2
*** 4
** 3
*** 6
@endmindmap
```
 
```plantuml
' Right to left
@startmindmap
right to left direction
* 1
** 2
*** 4
** 3
*** 6
@endmindmap
```
 
> Bottom to top is not fully implemented — workaround: use `top to bottom direction` + `left side`.
 
---
 
## Title, Caption, Header, Footer, Legend
 
```plantuml
@startmindmap
caption figure 1
title My super title
 
* <&flag>Debian
** <&globe>Ubuntu
*** Linux Mint
*** Kubuntu
** <&graph>LMDE
** <&star>Raspbian with a very long name
*** <s>Raspmbc</s> => OSMC
 
header
My super header
endheader
 
center footer My super footer
 
legend right
  Short
  legend
endlegend
@endmindmap
```
 
---
 
## Changing Style
 
### Node and depth-based styling
 
```plantuml
@startmindmap
<style>
mindmapDiagram {
    node {
        BackgroundColor lightGreen
    }
    :depth(1) {
        BackGroundColor white
    }
}
</style>
* Linux
** NixOS
** Debian
*** Ubuntu
**** Linux Mint
**** Kubuntu
@endmindmap
```
 
### Boxless node styling
 
```plantuml
@startmindmap
<style>
mindmapDiagram {
  node {
    BackgroundColor lightGreen
  }
  boxless {
    FontColor darkgreen
  }
}
</style>
* Linux
** NixOS
** Debian
***_ Ubuntu
**** Linux Mint
**** Kubuntu
@endmindmap
```
 
### Full node / arrow / root / leaf styling
 
```plantuml
@startmindmap
<style>
node {
    Padding 12
    Margin 3
    HorizontalAlignment center
    LineColor blue
    LineThickness 3.0
    BackgroundColor gold
    RoundCorner 40
    MaximumWidth 100
}
 
rootNode {
    LineStyle 8.0;3.0
    LineColor red
    BackgroundColor white
    LineThickness 1.0
    RoundCorner 0
    Shadowing 0.0
}
 
leafNode {
    LineColor gold
    RoundCorner 0
    Padding 3
}
 
arrow {
    LineStyle 4
    LineThickness 0.5
    LineColor green
}
</style>
 
* Hi =)
** sometimes i have node with long text
*** this results in a huge diagram
**** you can split with a\nnew line
**** or use MaximumWidth for auto word wrap
@endmindmap
```
 
---
 
## Creole and HTML Formatting
 
Creole and HTML are supported in node text and multiline nodes:
 
```plantuml
@startmindmap
* Formatting
left side
**:==Creole
  This is **bold**
  This is //italics//
  This is ""monospaced""
  This is --stricken-out--
  This is __underlined__
  This is ~~wave-underlined~~
--Unicode and icons--
  This is <U+221E> long
  This is a <&code> icon
;
**: <b>HTML Creole
  This is <b>bold</b>
  This is <i>italics</i>
  This is <s>stroked</s>
  This is <u>underlined</u>
  This is <color:blue>Blue</color>
  This is <back:orange>Orange background</back>
  This is <size:20>big</size>
;
right side
**:==Creole lines
----
Double line
====
Strong line
____
Dotted line
..My title..
;
**:==Creole lists
* Bullet list
* Second item
** Sub item
----
# Numbered list
# Second item
## Sub item
;
@endmindmap
```
 
---
 
## Full Example — Project Planning Mind Map
 
```plantuml
@startmindmap project_plan
title Product Launch Plan
 
<style>
mindmapDiagram {
  node {
    BackgroundColor #F8F9FA
    LineColor #AAAAAA
    RoundCorner 8
  }
  rootNode {
    BackgroundColor #4A90D9
    FontColor white
    LineColor #4A90D9
    RoundCorner 12
  }
  :depth(1) {
    BackgroundColor #EAF3FC
    LineColor #4A90D9
  }
  .risk {
    BackgroundColor #FFE4E1
    LineColor #E74C3C
  }
  .done {
    BackgroundColor #E8F8E8
    LineColor #27AE60
  }
}
</style>
 
* Product Launch
 
** Research <<done>>
*** Market analysis
*** Competitor review
*** User interviews
 
** Design
*** Wireframes <<done>>
*** UI components
*** Accessibility review
 
** Development
***:Backend API
 - Auth
 - REST endpoints;
***:Frontend
 - React app
 - Mobile PWA;
*** Testing <<risk>>
 
left side
 
** Marketing
*** Campaigns
**** Social media
**** Email
*** Press release <<risk>>
*** Landing page
 
** Operations
*** Infrastructure
*** Monitoring
*** On-call rota
 
** Launch
***_ Go/No-go checklist
***_ Rollout plan
***_ Rollback plan
@endmindmap
```
