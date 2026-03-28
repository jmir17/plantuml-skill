
---
name: plantuml
description: Use this skill whenever the user wants to create, edit, or generate diagrams using PlantUML. Triggers include any mention of "PlantUML", "UML diagram", "sequence diagram", "class diagram", "component diagram", "activity diagram", "state diagram", "use case diagram", "ER diagram", "C4 diagram", "architecture diagram", "flowchart in PlantUML", or any request to visually model software, systems, or processes. Also trigger when the user asks to "draw", "diagram", "model", or "visualize" relationships between classes, services, APIs, databases, or system components. Use this skill even if the user says "generate a diagram" without specifying PlantUML explicitly — it is the preferred diagramming format.
---
 
# PlantUML Diagram Generation Skill
 
PlantUML is a text-based diagramming tool. You write plain-text definitions and render them into diagrams. This skill covers how to generate high-quality PlantUML code for any diagram type.
 
## Quick Decision Guide
 
| What the user wants | Diagram type | Reference file |
|---|---|---|
| Flow between actors / time sequence | Sequence | references/sequence.md |
| Classes, attributes, inheritance | Class | references/class.md |
| Steps in a process / workflow | Activity | references/activity.md |
| Object states and transitions | State machine | references/state.md |
| Brainstorming / idea hierarchy | MindMap | references/mindmap.md |
| Actors and system functions | Use Case | references/usecase.md |
 
**When unsure, ask the user one clarifying question: "What are you trying to show — interactions over time, structure, or a process flow?"**
 
## General PlantUML Rules
 
All diagrams follow this envelope:
 
```plantuml
@startuml diagram_name
' optional skin and config
...diagram body...
@enduml
```
 
### Always apply these defaults
 
```plantuml
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam shadowing false
skinparam backgroundColor white
skinparam roundCorner 8
```
 
### Color palette (use consistently)
 
```plantuml
skinparam ArrowColor #555555
skinparam BorderColor #AAAAAA
skinparam BackgroundColor #F8F9FA
' Accent colors
' Primary:   #4A90D9
' Secondary: #7EC8A4
' Warning:   #F5A623
' Danger:    #E74C3C
```
 
## Workflow
 
1. **Read the user's request** — identify diagram type from the Quick Decision Guide above.
2. **Load the relevant reference file** — e.g. `view references/sequence.md`. Always read the reference before generating complex diagrams.
3. **Generate the PlantUML code** — in a fenced code block labelled `plantuml`.
4. **Render instructions** — tell the user how to render (see Rendering section below).
5. **Offer to refine** — ask if they want changes to layout, grouping, or style.
 
## Rendering Instructions (give to users)
 
Depending on their environment, users can render PlantUML in different ways:
 
- **VS Code**: Install the *PlantUML* extension by jebbs. Open the `.puml` file and press `Alt+D`.
- **Cursor**: Same PlantUML extension works. Use the preview pane.
- **Online**: Paste code at https://www.plantuml.com/plantuml/uml/
- **CLI**: `java -jar plantuml.jar diagram.puml` (requires Java + plantuml.jar)
- **Python**: `pip install plantuml` then use the `plantuml` package.
- **GitHub / GitLab**: Both render PlantUML in Markdown natively with fenced `plantuml` blocks.
 
## Output Format
 
Always output PlantUML in a fenced code block:
 
````
```plantuml
@startuml
...
@enduml
```
````
 
If the user wants a `.puml` file to download, create it with `create_file` and use `present_files`.
 
## Common Pitfalls
 
- Do NOT use spaces in participant/entity names without quoting them: use `participant "My Service"` not `participant My Service`
- Arrow direction matters in sequence diagrams: `->` (sync), `-->` (async/return), `->>` (async request)
- Always close groupings: `group`, `loop`, `alt`, `opt`, `par` all need `end`
- Entity names in ER diagrams must be unique across the diagram
 
## Reference Files
 
Load these with the `view` tool when needed:
 
- `references/sequence.md` — sequence diagram syntax, lifelines, notes, groups
- `references/class.md` — class diagrams, inheritance, associations, interfaces
- `references/activity.md` — activity diagrams (new syntax), swimlanes, forks
- `references/state.md` — state machines, composite states, concurrent regions, history, forks, entry/exit points
- `references/mindmap.md` — mind maps, OrgMode/Markdown/arithmetic syntax, colors, styles, left-right split
- `references/usecase.md` — use case diagrams, actors, packages, extensions, stereotypes
 
> ⚠️ MindMap uses `@startmindmap` / `@endmindmap` instead of `@startuml` / `@enduml`.
