# CLAUDE.md — MTGLeagueManager

This file provides guidance for AI assistants working on the MTGLeagueManager codebase.

## Project Overview

MTGLeagueManager is a **Magic: The Gathering league management application** built with **C# / .NET 4.5.1**. It manages players and matches for an MTG league using a **CQRS (Command Query Responsibility Segregation) + Event Sourcing** architecture.

## Solution Structure

```
MTGLeagueManager.sln              # Visual Studio 2015 solution
├── MTGLeagueManager/             # Core domain + console host (Exe)
├── MTGLeagueManager.Front/       # ASP.NET MVC 5 web frontend
└── LeagueManager.Test/           # NUnit test project
```

### MTGLeagueManager (Backend / Domain)

```
MTGLeagueManager/
├── Commands/
│   ├── Command.cs                # Base command class
│   ├── CreatePlayer.cs
│   ├── RenamePlayer.cs
│   ├── RemovePlayer.cs
│   ├── CreateMatch.cs
│   └── RemoveMatch.cs            # Also contains PlayMatch command
├── Events/
│   ├── Event.cs                  # Base event class (referenced in .csproj, file missing on disk)
│   ├── PlayerCreated.cs
│   ├── PlayerRenamed.cs
│   ├── PlayerRemoved.cs          # Referenced in .csproj, file missing on disk
│   ├── MatchCreated.cs
│   └── MatchRemoved.cs           # Also contains MatchPlayed event
├── Core/
│   ├── Aggregate.cs              # Base aggregate class
│   ├── EventStore.cs             # GetEventStore client implementation (TCP, port 1113)
│   ├── IEventStore.cs
│   ├── SqlEventStore.cs          # Alternative SQL event store (stub)
│   ├── MessageDispatcher.cs      # Central command/event dispatcher
│   ├── IHandleCommand.cs         # Command handler interface
│   ├── IApplyEvent.cs            # Event applier interface
│   └── ISubscribeTo.cs           # Event subscriber interface
├── ReadModel/
│   ├── Player.cs                 # Read-model player DTO
│   ├── PlayerList.cs             # In-memory read model projection
│   └── IPlayerListQueries.cs
├── Repository/
│   ├── IPlayerRepository.cs      # Also contains InMemoryPlayerRepository
│   └── PlayerRepository.cs       # MongoDB-backed player repository
├── Model/
│   └── Match.cs                  # Match domain model
├── PlayerAggregate.cs            # Handles CreatePlayer, RenamePlayer, RemovePlayer
├── MatchAggregate.cs             # Handles CreateMatch, RemoveMatch, PlayMatch
├── Domain.cs                     # Static wiring: sets up Dispatcher + ReadModel
├── Exceptions.cs                 # Domain exception types
├── Message.cs                    # Base message type
├── IHandleCommand.cs
└── Program.cs                    # Console host entry point
```

### MTGLeagueManager.Front (ASP.NET MVC Web)

```
MTGLeagueManager.Front/
├── Controllers/
│   ├── HomeController.cs         # Index, About, Contact (template stubs)
│   ├── AccountController.cs      # Standard ASP.NET Identity auth scaffolding
│   └── ManageController.cs
├── Views/
│   ├── Home/
│   ├── Account/
│   ├── Manage/
│   └── Shared/
├── Models/                       # MVC view models
├── App_Start/                    # RouteConfig, FilterConfig, etc.
├── Scripts/                      # JS (Bootstrap, jQuery)
├── Content/                      # CSS
└── Web.config
```

> **Note**: The frontend is largely ASP.NET MVC scaffolding and has **not yet been integrated** with the domain logic. HomeController only renders views with no domain data.

### LeagueManager.Test (NUnit Tests)

```
LeagueManager.Test/
├── BDDTest.cs                    # Base BDD test class (Given/When/Then pattern)
├── PlayerTest.cs                 # Tests for PlayerAggregate
├── MatchTest.cs                  # Tests for MatchAggregate
└── MatchOldTest.cs               # Legacy/older match tests
```

## Technology Stack

| Component         | Technology                                |
|-------------------|-------------------------------------------|
| Language          | C# targeting .NET 4.5.1                   |
| Build system      | MSBuild / Visual Studio 2015 solution     |
| Package manager   | NuGet (`packages.config` per project)     |
| Event store       | GetEventStore (EventStore.Client 3.4.0)   |
| Database          | MongoDB 2.2.1 (player repository)         |
| Serialization     | ServiceStack.Text 4.0.50 (JSON)           |
| Web framework     | ASP.NET MVC 5                             |
| Testing           | NUnit 3.0.1                               |

## Architecture: CQRS + Event Sourcing

The domain follows the **Edument CQRS Starter Kit** pattern:

```
Command → MessageDispatcher → Aggregate.Handle() → Events[]
                                                      ↓
                                             IEventStore.SaveEventsFor()
                                                      ↓
                                             EventSubscribers (ReadModel)
```

### Key Abstractions

- **`Aggregate`**: Base class. Implements `ApplyEvents()`. Each aggregate has an `Id` (Guid) and `EventsLoaded` counter.
- **`IHandleCommand<TCommand>`**: Implemented by aggregates. `Handle()` returns `IEnumerable` of new events.
- **`IApplyEvent<TEvent>`**: Implemented by aggregates. `Apply()` mutates state from historical events.
- **`ISubscribeTo<TEvent>`**: Implemented by read-model projections. `Handle()` updates the read model.
- **`MessageDispatcher`**: Wires command handlers to aggregates and routes published events to subscribers. Can scan via `ScanAssembly()` or `ScanInstance()`.
- **`IEventStore`**: Abstraction for loading/saving events. Production implementation uses GetEventStore TCP client.

### Aggregates

**`PlayerAggregate`** handles:
- `CreatePlayer` → emits `PlayerCreated`
- `RenamePlayer` → emits `PlayerRenamed`
- `RemovePlayer` → emits `PlayerRemoved`

**`MatchAggregate`** handles:
- `CreateMatch` → emits `MatchCreated`
- `RemoveMatch` → emits `MatchRemoved` (throws `MatchNotCreated` or `MatchAlreadyRemoved`)
- `PlayMatch` → emits `MatchPlayed` (throws `MatchNotCreated`, `MatchAlreadyRemoved`, or `MatchAlreadyPlayed`)

### Domain Exceptions

Defined in `Exceptions.cs`:
- `PlayerAlreadyCreated`
- `PlayerNotExist`
- `MatchNotCreated`
- `MatchAlreadyRemoved`
- `MatchAlreadyPlayed`

### Domain Wiring (`Domain.cs`)

```csharp
Domain.Setup();  // Wires everything together
// Creates: MessageDispatcher, PlayerRepository, PlayerAggregate, PlayerList read model
```

## External Service Dependencies

| Service       | Default Address         | Purpose                          |
|---------------|-------------------------|----------------------------------|
| GetEventStore | `localhost:1113` (TCP)  | Event persistence                |
| MongoDB       | `localhost:27017`       | Player repository                |
| MongoDB DB    | `mtgleaguemanager`      | Database name                    |
| MongoDB Coll  | `players`               | Collection name                  |

> **Important**: The console app (`Program.cs`) connects to MongoDB on startup. The `EventStore.cs` connects to GetEventStore for each read/write operation.

## Known Issues / Missing Files

The following files are listed in `MTGLeagueManager.csproj` but are **missing from disk** (the project will not compile without them):

- `Events/Event.cs` — base class that all events inherit from
- `Events/PlayerRemoved.cs` — event emitted when a player is removed

These files must be created before the project can build.

## Building

The solution targets **Visual Studio 2015 / MSBuild** with **.NET 4.5.1**.

```bash
# NuGet restore (required before first build)
nuget restore MTGLeagueManager.sln

# Build with MSBuild
msbuild MTGLeagueManager.sln /p:Configuration=Debug

# Or open MTGLeagueManager.sln in Visual Studio 2015+
```

Build outputs:
- `MTGLeagueManager/bin/Debug/MTGLeagueManager.exe`
- `MTGLeagueManager.Front/bin/` (ASP.NET MVC app)
- `LeagueManager.Test/bin/Debug/LeagueManager.Test.dll`

## Running Tests

Tests use **NUnit 3.0.1** with a **BDD-style Given/When/Then pattern**.

```bash
# With NUnit console runner
nunit3-console LeagueManager.Test/bin/Debug/LeagueManager.Test.dll

# Or run through Visual Studio Test Explorer
```

### Test Pattern

Tests inherit from `BDDTest<TAggregate>` (defined in `BDDTest.cs`):

```csharp
Test(
    Given(/* initial events */),
    When(new SomeCommand(...)),
    Then(new SomeEvent(...))          // assert events produced
    // or: ThenFailWith<SomeException>()
);
```

Tests are **pure in-memory** — no external services required. Aggregates are exercised directly without the dispatcher or event store.

## Code Conventions

- **Namespace**: `MTGLeagueManager`, `MTGLeagueManager.Commands`, `MTGLeagueManager.Events`, `MTGLeagueManager.Core`, `MTGLeagueManager.ReadModel`, `MTGLeagueManager.Repository`
- **Commands**: Plain C# classes in `Commands/`, inheriting `Command`. Public fields (not properties) for most commands.
- **Events**: Plain C# classes in `Events/`, inheriting `Event`. Mix of public fields and auto-properties.
- **Aggregates**: Implement both `IHandleCommand<T>` (write side) and `IApplyEvent<T>` (state reconstruction).
- **Read models**: Implement `ISubscribeTo<TEvent>` and use `lock` on shared collections for thread safety.
- **Error handling**: Domain rules enforced by throwing specific exception types in command handlers.
- **No async**: All domain logic is synchronous; async methods in repository (e.g. `GetByIdAsync`) are called synchronously (`.Wait()` / `.Result` pattern — legacy style).
- **Serialization**: Events are serialized/deserialized using `ServiceStack.Text` JSON serializer.
- **Event data**: Stored in a single GetEventStore stream named `"MTGEventStore2"` (hardcoded in `Core/EventStore.cs`).

## Adding New Features

### Adding a new Command + Event

1. Create `Commands/YourCommand.cs` inheriting from `Command`
2. Create `Events/YourEvent.cs` inheriting from `Event`
3. Add `IHandleCommand<YourCommand>` and `IApplyEvent<YourEvent>` to the relevant aggregate
4. Implement `Handle(YourCommand c)` (returns `IEnumerable` of events)
5. Implement `Apply(YourEvent e)` (mutates aggregate state)
6. Add `ISubscribeTo<YourEvent>` to any read model that needs to react
7. Add test cases in `LeagueManager.Test/` following the BDD pattern

### Adding a new Aggregate

1. Create `YourAggregate.cs` implementing `Aggregate`, `IHandleCommand<T>`, `IApplyEvent<T>`
2. Register it: `Dispatcher.ScanInstance(new YourAggregate())` in `Domain.Setup()`
3. Create a corresponding test class inheriting `BDDTest<YourAggregate>`

## Git Workflow

- Default branch: `master`
- Feature branches follow the pattern: `claude/<description>-<id>`
- Commit messages are lowercase, descriptive (e.g. `add mongodb repository`)
