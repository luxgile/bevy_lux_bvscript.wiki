# BVScript Design
This document aims to discuss and design a scripting language for Bevy (BVScript, pronounced Bevy Script).

Technical implementation is not to be discussed, as it can greatly change depending on language design.

**Note:** In the current state, the current target is to nail the general layout and language design. Afterwards create a "BVScript Reference" with all keywords, operators and Bevy's examples reimplemented.

## What problems does this language aim to solve?
Scripting languages are generally designed (in the context of games) for fast prototyping and to be beginner-friendly. Bevy's workflow conflicts with the following:
- Rust itself: ownership, lifetimes, traits, etc. are usually very difficult to understand for Rust first-timers.
- Game setup: This usually relies on "setup" systems, soon to be replaced with [Bevy's Next Generation Scene/UI System](https://github.com/bevyengine/bevy/discussions/14437). These systems won't go away, but their main function will be to "spawn this scene" instead of defining the scene itself. This can be further simplified.
- Queries: The syntax is complex, very error-prone, and hard to read.
- Iteration: Compiling and playing the game to fine-tune values is very slow. 

## Requirements
- Simple syntax.
- High-level.
- Safe language, prioritize error logging over crashing.
- Hot reload support.
- Mutability implied (but can be hinted).
- Designed specifically for Bevy (won't work outside of it).
- Target: prototyping, fast iterations, and beginner developers.
- LSP integration for editors like VSCode, Vim, or RustRover.
- Automatic memory management (Most likely reference counting).
- Must be able to create a project using only BVScript.

## Suggestions
- Given working with an ECS engine is like working with a database, a SQL-like language for queries could be considered.

## Syntactic Suggestions
Visual examples work better than a huge list of definitions, so here are a few iterations and the evolution between them. 

### 1. Rust-like

``` rust
#Component
struct Position
    x, y

#Component
struct Velocity
    dx: float
    dy: float

#Component
struct Player

#System(Setup)
fn spawn_player(commands)
    commands.spawn(Player, Position {0, 0}, Velocity {10, -0.5})

#System(Update)
fn apply_velocity
query: Position, Velocity with Player
    print("Start of system!")
    for query(position, velocity)
        position.x += velocity.dx
        position.y += velocity.dy
```
- Very verbose but closer to Rust
- Query definition implied in language design
- Type hints required on queries; otherwise, they can be implied.

### 2. Abreviated
A second iteration on the previous example:
``` rust
#Component
    struct Position x, y
    struct Velocity dx: float, dy: float
    struct Player

system SpawnPlayer on Setup
    // Position is by default zero-assigned.
    commands.spawn(Player, Position, Velocity {10, -0.5})

system ApplyVelocity on Update
query VelocityQuery Position, Velocity with Player
    position.x += velocity.x
    position.y += velocity.y

// Example of an anonymous query. If multiple are needed they can be named.
system ApplyGravity query Velocity with Player on Update
    for query(velocity)
        velocity.y -= 9.8
```
Ignoring how highlighting makes this a bit difficult to read:
- More verbose but "human-readable"
- Traits or "tags" can be scoped to avoid repetition.
- Systems compile to functions, but specific definitions allow auto-registering, special autocompletion, and other QOL such as when to run or directly iterate over the query. This applies as well to queries.
- System and queries definition can be declared in any order if it can be implied by the syntax.

### 3. Less-SQL & more declarative
Iteration on previous example, with more direct declaration and less SQL syntax.
``` rust
#Component
    struct Position x, y
    struct Velocity dx: float, dy: float
    struct Player

fn setup(app)
    app.system(Setup, SpawnPlayer)
    app.system(Update, ApplyVelocity)

system SpawnPlayer
    commands.spawn(Player, Position, Velocity {10, -0.5})

system ApplyVelocity 
    query = get_query(Position, Velocity).with(Player)
    for query(position, velocity)   
        position.x += velocity.dx
        position.y += velocity.dy
```
- Although it might look like queries are always created, they can be cached internally.
- If we treat each file as a plugin: Plugins can have some functions be called automatically similar to Unity's "Awake" and Godot's "_ready". 

### 4. SQL Queries
Small iteration on previous example, defining queries with SQL-like syntax.
``` rust
#Component
    struct Position x, y
    struct Velocity dx: float, dy: float
    struct Player

fn setup(app)
    app.system(Setup, spawn_player)
    app.system(Update, apply_velocity)

system spawn_player()
    commands.spawn(Player, Position, Velocity {10, -0.5})

system apply_velocity()
    query = $:Position, Velocity with Player
    for query(position, velocity)
        position.x += velocity.dx
        position.y += velocity.dy
```
- Directly obtain a query from its definition.

## References
- [GDScript](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
- [Python](https://docs.python.org/3/reference/index.html)
- [SQL](https://www.w3schools.com/sql/sql_quickref.asp)
- [Flecs](https://github.com/SanderMertens/flecs)
