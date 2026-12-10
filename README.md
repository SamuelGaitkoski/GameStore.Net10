# ASP.NET Core with .NET 10

A learning project built while following **Julio Casal**'s **ASP.NET Core Full Course For Beginners (.NET 10)** on YouTube.

📺 Video: [ASP.NET Core Full Course For Beginners (.NET 10) — Julio Casal](https://www.youtube.com/watch?v=YbRe4iIVYJk&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=2)

## About

The project is **GameStore.Api**, the backend for a video game store. The frontend team already built the game catalog UI. The backend's job is to keep the game data in a database and expose it through a **REST API** with endpoints to **create, read, update and delete** games.

Built step by step through the course:

- Creating, running and debugging an ASP.NET Core app from scratch
- REST API concepts and the CRUD endpoints
- **DTOs** (data transfer objects) as the contract between the API and the frontend
- Organizing endpoints with **extension methods** and **route groups**
- **Input validation** with data annotations
- Database support with **Entity Framework Core** and **SQLite**
- The ASP.NET Core **configuration** system
- **Dependency injection** and service lifetimes
- Mapping entities to DTOs
- **Asynchronous programming** with `async` and `await`
- Connecting the API to a React frontend

The same course was also recorded for .NET 8. That version lives in [GameStore](https://github.com/SamuelGaitkoski/GameStore). Only this repo's top folder is named `GameStore.Net10`. Everything inside uses the names from the video.

## Tech stack

| | Version |
| --- | --- |
| .NET SDK | 10.0.x (`net10.0`) |
| Microsoft.EntityFrameworkCore.Sqlite | 10.0.1 |
| Microsoft.EntityFrameworkCore.Design | 10.0.1 |
| dotnet-ef tool | 10.0.1 |
| Editor | Visual Studio Code |

## Project structure

```
GameStore.Net10/
├── GameStore.slnx                  # solution file (new XML format)
└── GameStore.Api/
    ├── GameStore.Api.csproj        # project file
    ├── Program.cs                  # app startup
    ├── appsettings.json            # configuration (logging, connection string)
    ├── appsettings.Development.json
    ├── games.http                  # REST Client requests
    ├── Properties/
    │   └── launchSettings.json     # local run profiles
    ├── Data/
    │   ├── GameStoreContext.cs     # the EF Core DbContext
    │   ├── DataExtensions.cs       # AddGameStoreDb (register + seed), MigrateDb
    │   └── Migrations/             # InitialCreate migration + model snapshot
    ├── Dtos/
    │   ├── GameSummaryDto.cs       # a game in the list (genre name)
    │   ├── GameDetailsDto.cs       # one game (genre id)
    │   ├── CreateGameDto.cs        # POST payload, validated
    │   ├── UpdateGameDto.cs        # PUT payload, validated
    │   └── GenreDto.cs
    ├── Endpoints/
    │   ├── GamesEndpoints.cs       # /games CRUD
    │   └── GenresEndpoints.cs      # /genres
    └── Models/
        ├── Game.cs                 # entities stored in the database
        └── Genre.cs
```

The project is built step by step; the sections below follow the order of the course.

## Running it

```bash
cd GameStore.Api
dotnet run
```

The API listens on `http://localhost:5269`. On startup it creates `GameStore.db` (SQLite), applies the migrations and seeds the genres. Then use the requests in `GameStore.Api/games.http` with the REST Client extension.

## Setting up the development environment

You need two things installed:

- **The .NET SDK**: builds and runs .NET apps
- **Visual Studio Code**: the editor used across the course

### Checking the .NET SDK

Open the VS Code terminal with **Terminal → New Terminal**, or with the shortcut:

| | Windows / Linux | macOS |
| --- | --- | --- |
| Open/close the terminal | `` Ctrl+` `` or `Ctrl+J` | `` Ctrl+` `` or `Cmd+J` |

Then use the **.NET CLI** (command line interface), the `dotnet` command:

```bash
dotnet --version   # the installed SDK version, e.g. 10.0.404
dotnet --info      # SDK, runtimes, OS and other install details
```

If both commands print their information without errors, .NET is installed correctly.

### The C# Dev Kit extension

In the **Extensions** view, install **C# Dev Kit** (by Microsoft). It's the main extension for building C# and .NET apps in VS Code. It installs three extensions:

| Extension | What it does |
| --- | --- |
| **C#** | Base language support: syntax highlighting, IntelliSense, navigation |
| **C# Dev Kit** | Extra tooling: the **Solution Explorer**, managing projects and NuGet packages, running unit tests |
| **.NET Install Tool** | Used by the other two extensions to download a .NET SDK or runtime when they need one |

## Creating the project

There are two ways to create a .NET project.

### With the .NET CLI

```bash
dotnet new list                # every project template the SDK knows
dotnet new web -n GameStore.Api   # an empty ASP.NET Core app named GameStore.Api
```

`web` is the short name of the **ASP.NET Core Empty** template.

### With the C# Dev Kit (used in the course)

1. Open the **Command Palette**: **View → Command Palette**, or `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS).
2. Type `.NET` and pick **.NET: New Project...**.
3. Pick the **ASP.NET Core Empty** template.
4. Pick the folder that becomes the workspace (here `GameStore.Net10`).
5. Name the project **`GameStore.Api`**.
6. Pick the solution file format: **`.slnx`**.
7. Click **Create Project**.

**Why ASP.NET Core Empty and not ASP.NET Core Web API?** The Web API template comes with extra files and configuration that can be confusing at first. The Empty template is a clean slate with only what's needed to start, so every file added later has a clear purpose.

**`.sln` vs `.slnx`:** both are **solution files**. A solution tells VS Code which projects you're working with and how they relate. `.sln` is the old format, hard to read and edit by hand. `.slnx` is the newer XML format, short and readable:

```xml
<Solution>
  <Project Path="GameStore.Api/GameStore.Api.csproj" />
</Solution>
```

Prefer `.slnx` whenever possible.

The CLI equivalent of what the C# Dev Kit does is:

```bash
dotnet new sln -n GameStore --format slnx
dotnet new web -n GameStore.Api -o GameStore.Api
dotnet sln GameStore.slnx add GameStore.Api/GameStore.Api.csproj
```

### File Explorer vs Solution Explorer

VS Code has two views of the project:

- **File Explorer** (`Ctrl+Shift+E` / `Cmd+Shift+E`): the **physical** view. It shows every file on disk, including the solution file and the `bin` and `obj` folders.
- **Solution Explorer** (added by the C# Dev Kit, at the bottom of the Explorer): a **virtual** view that shows what matters for C# development. Right-click a project or folder to create C# files (classes, records, interfaces...), add NuGet packages, reference other projects, and build or run.

The course uses both, but mostly the File Explorer, because it shows everything that's in the project.

## The project files

### Program.cs

The only C# file so far. It holds the code that **bootstraps** (starts) the app:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```

`app` is a **`WebApplication`**, the **host** of the app. The host provides an **HTTP server** so the app can listen for HTTP requests.

The `WebApplication` isn't created directly. It's made with the **builder pattern**:

1. `WebApplication.CreateBuilder(args)` creates a **builder**. Use it (`builder.Services`, `builder.Configuration`...) to register **services** and configuration for the app.
2. `builder.Build()` produces the `WebApplication`, with sensible defaults:
   - the **Kestrel** web server
   - configuration read from `appsettings.json`, environment variables and command-line arguments
   - logging
3. Then configure the **HTTP request pipeline**: what happens when requests arrive. `app.MapGet("/", ...)` says: when a **GET** request arrives at the **root** (`/`), reply with `Hello World!` in plain text.
4. `app.Run()` starts the app on Kestrel and blocks until it's stopped.

So `Program.cs` has two sections: **configure services** (before `Build()`) and **configure the request pipeline** (after it).

### GameStore.Api.csproj

The **project file**, which every .NET project has:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

- **`Sdk="Microsoft.NET.Sdk.Web"`**: the type of project, a **web** app. It brings in the libraries made for ASP.NET Core apps.
- **`TargetFramework`**: the set of .NET APIs the app can use. A higher version has more and newer APIs. `net10.0` means .NET 10.
- **`Nullable`**: turns on **nullable reference types**, so the compiler warns when something that might be `null` is used as if it can't be.
- **`ImplicitUsings`**: adds common `using` directives (`System`, `System.Linq`, `Microsoft.AspNetCore.Builder`...) automatically, so files don't have to repeat them.

### appsettings.json and appsettings.Development.json

Where you put **configuration**, so it isn't hard-coded in C#:

- `appsettings.json` is used in **every environment**.
- `appsettings.Development.json` is used only in the **Development** environment, on top of `appsettings.json`. Its values win when both set the same key.

### Properties/launchSettings.json

Defines **profiles**: settings for running the app during **local development**. Nothing here is used in production.

```json
"http": {
  "commandName": "Project",
  "dotnetRunMessages": true,
  "launchBrowser": true,
  "applicationUrl": "http://localhost:5269",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development"
  }
}
```

- **`applicationUrl`**: where the app listens. The port is picked at random when the project is created, so yours will be different. In this repo it's **`5269`**.
- **`environmentVariables`**: environment variables set when running with this profile. **`ASPNETCORE_ENVIRONMENT=Development`** tells ASP.NET Core it's running in the Development environment, not Production. That's why `appsettings.Development.json` gets loaded.
- The **`https`** profile adds an HTTPS URL (`https://localhost:7293`) next to the HTTP one, to run locally over HTTPS.

### bin and obj

- **`obj/`**: intermediate files .NET produces while building.
- **`bin/`**: the build output, including the final **`GameStore.Api.dll`**.

Both are generated on every build and are in `.gitignore`.

### GameStore.slnx

The solution file. It lists the projects in the workspace and how they relate. It's what powers the **Solution Explorer**.

## Building the app

Any of these works:

- **Solution Explorer:** right-click `GameStore.Api` → **Build**.
- **.NET CLI:** inside `GameStore.Api/`, run `dotnet build`. Works inside or outside VS Code.
- **VS Code build task:** `Ctrl+Shift+B` (`Cmd+Shift+B` on macOS) → **dotnet: build**.

The output, `GameStore.Api.dll`, lands in `bin/Debug/net10.0/`.

## Running the app

### With the debugger (F5)

Press **F5**. The first time, VS Code asks:

1. **Which debugger:** pick **C#**.
2. **Which launch configuration:** pick **C#: GameStore.Api [http]**. These options come from the profiles in `launchSettings.json`. The course uses **http** to keep things simple and avoid HTTPS certificate issues. It's also the default profile.

VS Code builds the project, starts it, and opens a browser at the root URL, which shows **Hello World!** because of the `MapGet("/", ...)` in `Program.cs`.

Running this way attaches the **debugger**:

- Click left of a line number to add a **breakpoint**. Execution stops there.
- Hover over variables to see their values, or look at the **Variables**, **Watch** and **Call Stack** panels.
- Click **Continue** (▶) to resume and **Stop** (■) to end the session.

A breakpoint on `app.Run();` stops during **startup**. A breakpoint inside the `MapGet` lambda stops each time a **GET /** request arrives.

You can also start debugging from the Solution Explorer: right-click `GameStore.Api` → **Debug → Start New Instance**.

### Without the debugger

Faster for the normal dev loop, because no debugger has to attach:

- **`Ctrl+F5`**
- **Solution Explorer:** right-click `GameStore.Api` → **Debug → Start Without Debugging**
- **.NET CLI**, inside `GameStore.Api/`:

  ```bash
  dotnet run
  ```

  `dotnet run` builds the app, then starts it with the **first profile** in `launchSettings.json` (`http`). The console shows where the app listens, the environment and the content root:

  ```
  info: Microsoft.Hosting.Lifetime[14]
        Now listening on: http://localhost:5269
  info: Microsoft.Hosting.Lifetime[0]
        Hosting environment: Development
  ```

  Stop it with `Ctrl+C`. The course mostly uses `dotnet run`, because the console output always shows what's going on.

### Not opening a browser on every run

Each F5 or Ctrl+F5 opens a new browser tab. A REST API doesn't need a browser: it can be tested right in VS Code (see [Testing the API with REST Client](#testing-the-api-with-rest-client)). To stop it, set **`launchBrowser`** to **`false`** in the `http` profile of `launchSettings.json`.

`dotnet run` doesn't open a browser either way.

## What is a REST API?

### Why apps need an API

Think about the apps on your phone, like a weather app, LinkedIn or Spotify. They use a lot of data, but that data can't live on the phone, the **client**: there's too much of it, and it has to be fresh all the time. So it comes from a **server**, a computer that usually lives somewhere in the cloud.

Clients talk to that server through an **API** (**Application Programming Interface**): the way a service defines the **functions** it provides to clients. For example, Spotify's cloud service could have:

- a **get recent songs** function that receives a username and returns that user's 10 most recent songs
- a **play song** function that receives a song name and returns the stream for that song

A service can offer dozens or hundreds of functions like these. The API lets clients say what they want, so the service can understand and fulfill the request.

### What is REST

**REST** stands for **Representational State Transfer**. It's an **architectural style**: a set of guiding principles that impose conditions on how an API should work. Following them lets you build APIs that are **scalable**, **flexible** and **independent of the technology** used on the client and on the server. A **REST**, or **RESTful**, API is one that conforms to the REST architectural style.

### Resources and URIs

A **resource** is any object, document or thing that the API can receive from or send to clients. In GameStore the main resource is **games**: that's what clients want to query and change. In Spotify a resource could be songs; in LinkedIn, users and posts.

Resources are hosted on a **domain** (a public domain, an intranet location, or `localhost` on your machine) and reached over **HTTP** or **HTTPS**. HTTPS is a must in public environments. Combined, these make a **URI** (**Uniform Resource Identifier**), which clients use to identify and reach the resources:

```
https://gamestore.com/games
└─┬─┘   └─────┬─────┘└─┬──┘
scheme     domain    resource
```

A URI can have more parts, like a port (`:5269`) or a query string (`?page=2`), but these are the essential ones.

### HTTP methods and CRUD

Clients interact with a REST API like with web pages: they send an **HTTP request** with the resource's URI, and the server sends back an **HTTP response**. What the request does depends on the **HTTP method**:

| Method | Does | CRUD |
| --- | --- | --- |
| `POST` | Creates a new resource | **C**reate |
| `GET` | Retrieves the representation (state) of a resource | **R**ead |
| `PUT` | Updates an existing resource | **U**pdate |
| `DELETE` | Deletes a resource | **D**elete |

Because they create, read, update and delete, these are known as the **CRUD** operations. There are other methods (like `PATCH`), but the course focuses on these four.

### The games REST API

**Get all games:**

```http
GET https://gamestore.com/games
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  { "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" },
  { "id": 2, "name": "Final Fantasy VII Rebirth", "genre": "RPG", "price": 69.99, "releaseDate": "2024-02-29" }
]
```

A response has:

- a **status code**: `200 OK` means the operation succeeded. There are many others, many of them for failures.
- a **body**: here, the list of games.

The body isn't HTML: it's **JSON** (**JavaScript Object Notation**), the de facto format for REST APIs because it's easy to read and write and every major programming language supports it.

**Get one game:** add the resource's identifier to the URI.

```http
GET https://gamestore.com/games/1
```

The server responds with `200 OK` and that game's state, if it finds it, or `404 Not Found` if it doesn't.

**Create a game:** send a `POST` to the games URI, with the desired state in the **request body**.

```http
POST https://gamestore.com/games
Content-Type: application/json

{ "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" }
```

The server usually replies with **`201 Created`**, the created resource in the body (including the **id** the server assigned, since the client didn't send one), and a **`Location`** header with the URI of the new resource.

**Update a game:** send a `PUT` to the game's URI, with the new state in the body.

```http
PUT https://gamestore.com/games/1
Content-Type: application/json

{ "name": "Street Fighter II Turbo", "genre": "Fighting", "price": 9.99, "releaseDate": "1992-07-15" }
```

`PUT` **completely replaces** the state of the game with that id. The server typically responds with **`204 No Content`**: it worked, and there's nothing to send back.

**Delete a game:** send a `DELETE` to the game's URI.

```http
DELETE https://gamestore.com/games/1
```

The server usually responds with **`204 No Content`**.

In summary:

| Endpoint | Request body | Success response |
| --- | --- | --- |
| `GET /games` | — | `200 OK` + all games |
| `GET /games/{id}` | — | `200 OK` + the game (`404 Not Found` if it doesn't exist) |
| `POST /games` | the new game | `201 Created` + the game + `Location` header |
| `PUT /games/{id}` | the updated game | `204 No Content` |
| `DELETE /games/{id}` | — | `204 No Content` |

Common status codes:

| Status | Meaning |
| --- | --- |
| `200 OK` | It worked, and the body has the result |
| `201 Created` | A new resource was created |
| `204 No Content` | It worked, and there's nothing in the body |
| `400 Bad Request` | The request was invalid, like missing or wrong data |
| `404 Not Found` | The resource doesn't exist |
| `500 Internal Server Error` | Something went wrong on the server |

`2xx` means success, `4xx` a problem with the request (client error), `5xx` a problem on the server.

## Testing the API with REST Client

A REST API can be tested right in VS Code, without a browser, with the **REST Client** extension (by **Huachao Mao**). It's one of the most popular extensions for this, and very easy to use.

With it installed, create a file ending in **`.http`** and write requests in it: the **HTTP method** and the **URL**. In this project it's **`GameStore.Api/games.http`**:

```http
GET http://localhost:5269
```

The host and port come from `applicationUrl` in the `http` profile of `launchSettings.json`.

1. Start the API: `dotnet run` inside `GameStore.Api/`.
2. Click **Send Request**, which appears above the request.
3. The response opens on the right: the status (`200 OK`), headers like `Content-Type: text/plain; charset=utf-8`, and the body (`Hello World!`).

Requests in the same file are separated by a line with **`###`**:

```http
GET http://localhost:5269/games

###
GET http://localhost:5269/games/1
```

For requests with a body (`POST`, `PUT`), add a `Content-Type` header, then **one empty line**, then the body:

```http
POST http://localhost:5269/games
Content-Type: application/json

{
  "name": "Super Mario Bros. Wonder"
}
```

The empty line is required: it's how REST Client (and HTTP itself) separates the headers from the body.

## The games endpoints

### DTOs (data transfer objects)

Before returning games, the API needs a **representation** of a game to send to the client. That's a **DTO** (**data transfer object**). A DTO is a **contract** between the client and the server: a shared agreement about how the data is transferred and used. It holds every property the API agrees to return.

DTOs live in a **`Dtos`** folder (Solution Explorer → right-click `GameStore.Api` → **New Folder**, then right-click `Dtos` → **New File... → Record**).

`Dtos/GameDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record GameDto(
    int Id,
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate
);
```

**Why a `record` and not a `class`?** Records are ideal for **simple data** that's carried from one place to another without being modified: they're **immutable** by default, compare by **value**, and need much less boilerplate than a class.

- `record` is short for `record class`. Both mean the same thing.
- This is a **positional record**: the properties are declared in the parentheses (the **primary constructor**), and C# generates a read-only (`init`) property for each one. The other syntax declares the properties inside `{ }`, like a class.
- **`DateOnly`** holds a date without a time, which is all a release date needs.

### GET /games: all games

To keep things simple at first, the games live in a **`List<GameDto>`** in memory, in `Program.cs`. It's replaced by a real database later.

```csharp
using GameStore.Api.Dtos;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

List<GameDto> games = [
    new (
        1,
        "Street Fighter II",
        "Fighting",
        19.99M,
        new DateOnly(1992, 7, 15)),
    // ...two more games
];

// GET /games
app.MapGet("/games", () => games);

app.Run();
```

- **`using GameStore.Api.Dtos;`**: `GameDto` lives in that namespace. In VS Code, put the cursor on `GameDto` and press `Ctrl+.` (`Cmd+.` on macOS) to add the `using` automatically.
- **`19.99M`**: without a suffix, `19.99` is a **`double`**, and C# doesn't convert `double` to `decimal` implicitly, so the compiler shows an error. The **`M`** suffix makes it a **`decimal`** literal.
- **`[ ... ]`** is a **collection expression**, and **`new (...)`** is a **target-typed `new`**: the compiler knows the type from `List<GameDto>`.

`MapGet` takes two parameters:

1. The **route pattern**: `"/games"`. Requests whose path matches it are handled here.
2. The **handler**: what to do when a matching request arrives. Here a lambda, `() => games`, one of the simplest ways to write a handler.

When a handler returns an object, ASP.NET Core **serializes it to JSON** and responds with `200 OK` and `Content-Type: application/json`. The list becomes a JSON **array**, one element per game:

```http
GET http://localhost:5269/games
```

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

[
  { "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" },
  { "id": 2, "name": "Final Fantasy VII Rebirth", "genre": "RPG", "price": 69.99, "releaseDate": "2024-02-29" },
  { "id": 3, "name": "Astro Bot", "genre": "Platformer", "price": 59.99, "releaseDate": "2024-09-06" }
]
```

The C# property names (`Name`, `ReleaseDate`) become **camelCase** in the JSON (`name`, `releaseDate`), the default of ASP.NET Core's JSON serializer.

### GET /games/{id}: one game

The RESTful way to get one resource is to add its **unique identifier** to the URI: `GET /games/1` returns game 1.

```csharp
// GET /games/1
app.MapGet("/games/{id}", (int id) => games.Find(game => game.Id == id));
```

- **`{id}`** in the route pattern is a **route parameter**: a placeholder for the value in that part of the URL.
- The handler's **`int id`** parameter has the **same name**, so ASP.NET Core binds it from the route: `/games/1` gives `id = 1`. It also converts the text `"1"` to an `int`.
- **`games.Find(...)`** returns the first game whose `Id` matches, or **`null`** if there isn't one.

```http
GET http://localhost:5269/games/1
```

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{ "id": 1, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" }
```

For now, an id that doesn't exist (`/games/5`) returns `200 OK` with a `null` body. That's fixed later in [Handling games that don't exist](#handling-games-that-dont-exist).

### POST /games: create a game

Creating a game needs a new DTO for the **incoming payload**: the data the client sends.

`Dtos/CreateGameDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record CreateGameDto(
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate
);
```

It has **no `Id`**: the id is usually generated by the **server** when the resource is created, not sent by the client.

The endpoint, in `Program.cs`:

```csharp
const string GetGameEndpointName = "GetGame";

// ...

// GET /games/1
app.MapGet("/games/{id}", (int id) => games.Find(game => game.Id == id))
    .WithName(GetGameEndpointName);

// POST /games
app.MapPost("/games", (CreateGameDto newGame) =>
{
    GameDto game = new(
        games.Count + 1,
        newGame.Name,
        newGame.Genre,
        newGame.Price,
        newGame.ReleaseDate
    );

    games.Add(game);

    return Results.CreatedAtRoute(GetGameEndpointName, new { id = game.Id }, game);
});
```

- **`MapPost`** handles `POST` requests. There's a `Map...` method for each HTTP method.
- **`CreateGameDto newGame`**: since it's a complex type and isn't in the route, ASP.NET Core **deserializes the JSON request body** into it.
- **`games.Count + 1`** gives the new game an id. It's enough for the in-memory list, but it isn't a safe way to generate ids: after a game is deleted, `Count + 1` can repeat an id that's still in use (delete game 1 of 3, and the next game also gets id 3). The database generates ids properly later.
- The handler builds a full **`GameDto`** from the payload and adds it to the list.

#### 201 Created with CreatedAtRoute

The convention for a successful `POST` is **`201 Created`**, with the created resource in the body. **`Results.CreatedAtRoute`** does that, and also builds the **`Location`** header: the URL where the client can get the new resource. It takes:

1. **The name of the route** that gets one game: `GetGameEndpointName`. A route has no name by default, so **`.WithName(...)`** is chained on the `GET /games/{id}` endpoint to give it one.
2. **The route values** to fill that route's parameters: `new { id = game.Id }`, an **anonymous type** with an `id` property, matching `{id}`.
3. **The body**: the created `game`.

**Don't hard-code the same string twice.** `"GetGame"` was first written in both `WithName` and `CreatedAtRoute`. A typo in one would break the link between them. Instead, it's a **constant**, `GetGameEndpointName`, used in both places. In VS Code: click the lightbulb on the string → **Introduce local constant**, then **F2** to rename it. The constant goes at the top of `Program.cs`, after the `using` directives.

```http
POST http://localhost:5269/games
Content-Type: application/json

{
  "name": "Super Mario Bros. Wonder",
  "genre": "Platformer",
  "price": 59.99,
  "releaseDate": "2023-10-20"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Location: http://localhost:5269/games/4

{ "id": 4, "name": "Super Mario Bros. Wonder", "genre": "Platformer", "price": 59.99, "releaseDate": "2023-10-20" }
```

The `Location` URL can be pasted into the `GET /games/{id}` request to get the new game.

### PUT /games/{id}: update a game

The `PUT` payload gets its own DTO, `Dtos/UpdateGameDto.cs`. It has the same properties as `CreateGameDto`, and no `Id`, since the id comes from the URL:

```csharp
namespace GameStore.Api.Dtos;

public record UpdateGameDto(
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate
);
```

Keeping a separate DTO for each operation lets them change independently later.

```csharp
// PUT /games/1
app.MapPut("/games/{id}", (int id, UpdateGameDto updatedGame) =>
{
    var index = games.FindIndex(game => game.Id == id);

    games[index] = new GameDto(
        id,
        updatedGame.Name,
        updatedGame.Genre,
        updatedGame.Price,
        updatedGame.ReleaseDate
    );

    return Results.NoContent();
});
```

- The handler receives **two parameters**: `id` from the **route** (it matches `{id}`) and `updatedGame` from the **request body** (it's a complex type). ASP.NET Core figures out where each comes from.
- **`FindIndex`** returns the position of the game in the list.
- **`games[index] = new GameDto(...)`** replaces the whole game with a new one. `GameDto` is an immutable record, so it's replaced, not modified.
- **`Results.NoContent()`** returns **`204 No Content`**, the convention for a successful `PUT`.

```http
PUT http://localhost:5269/games/1
Content-Type: application/json

{
  "name": "Street Fighter II Turbo",
  "genre": "Fighting",
  "price": 9.99,
  "releaseDate": "1992-07-15"
}
```

The response is `204 No Content`, and `GET /games/1` now returns the new name and price.

For now, an id that doesn't exist makes `FindIndex` return **`-1`**, and `games[-1]` throws an `ArgumentOutOfRangeException`, which ASP.NET Core turns into **`500 Internal Server Error`**. That's fixed in [Handling games that don't exist](#handling-games-that-dont-exist).

**A note on thread safety.** Several `PUT` requests can arrive at the same time, each on its own thread, and all of them change the same `games` list. `List<T>` isn't **thread-safe**, so concurrent changes can corrupt the data. A production app would need a thread-safe collection (like the ones in `System.Collections.Concurrent`) or locking. Here the list is only a temporary step: it's replaced by a database later.

### DELETE /games/{id}: delete a game

`DELETE` needs no DTO: it only receives the id, and returns no body.

```csharp
// DELETE /games/1
app.MapDelete("/games/{id}", (int id) =>
{
    games.RemoveAll(game => game.Id == id);

    return Results.NoContent();
});
```

- **`RemoveAll`** removes every game whose `Id` matches, here at most one.
- **`Results.NoContent()`**: **`204 No Content`**, the convention for a successful `DELETE`.

The endpoint doesn't check whether the game exists. The convention for `DELETE` is that **after the request, the resource doesn't exist**, whether or not it existed before. Deleting game 1 twice returns `204 No Content` both times: the client doesn't need to know whether it was there. This makes `DELETE` **idempotent**: repeating it has the same effect as doing it once.

```http
DELETE http://localhost:5269/games/1
```

### Handling games that don't exist

Getting a game that doesn't exist, like `GET /games/5`, returned **`200 OK`** with a **`null`** body. That's wrong twice: the request didn't succeed, and `null` isn't a game. REST guidelines say that when the resource isn't there, the API should return **`404 Not Found`**.

```csharp
// GET /games/1
app.MapGet("/games/{id}", (int id) =>
{
    var game = games.Find(game => game.Id == id);

    return game is null ? Results.NotFound() : Results.Ok(game);
})
.WithName(GetGameEndpointName);
```

- The handler now has a **block body** (`{ }`) so it can hold more than one statement.
- **`var game`** is a **`GameDto?`** (nullable): `Find` returns `null` when nothing matches.
- **`Results.NotFound()`** returns `404 Not Found`. **`Results.Ok(game)`** returns `200 OK` with the game as JSON.

`PUT` has the same problem, since it also has to find the game first. `FindIndex` returns **`-1`** when nothing matches:

```csharp
var index = games.FindIndex(game => game.Id == id);

if (index == -1)
{
    return Results.NotFound();
}
```

Now `GET /games/5` and `PUT /games/5` both return `404 Not Found`, instead of `200 OK` with `null` and a `500` error.

**`404` or create it?** Returning `404 Not Found` from a `PUT` for a missing resource is debated. HTTP also allows a `PUT` to **create** the resource at that URI when it doesn't exist (an "upsert"), answering `201 Created`. There's no single right answer. The course returns `404 Not Found`, because the server, not the client, is the one that generates ids.

## Organizing the endpoints

### Moving the endpoints out of Program.cs

With every endpoint in `Program.cs`, the file keeps growing, and it gets harder to find things and make quick changes. The endpoints move to their own class, **`Endpoints/GamesEndpoints.cs`**, which also gives one method to map them all at once.

That method is an **extension method**: a static method that looks like a new method on an existing type, without changing the type. Rules:

- It lives in a **`static` class**.
- It's a **`public static`** method.
- Its first parameter starts with **`this`**, followed by the type being extended. Here that's **`WebApplication`**, the type of `app` in `Program.cs`.

```csharp
using GameStore.Api.Dtos;

namespace GameStore.Api.Endpoints;

public static class GamesEndpoints
{
    const string GetGameEndpointName = "GetGame";

    private static readonly List<GameDto> games = [
        // ...the three games
    ];

    public static void MapGamesEndpoints(this WebApplication app)
    {
        // GET /games
        app.MapGet("/games", () => games);

        // ...the other four endpoints, unchanged
    }
}
```

- The **games list** and the **`GetGameEndpointName` constant** move into the class too.
- The list is now a **field**, so it's **`private static`** (a static class can only have static members) and **`readonly`**: it's never assigned again after the class is set up. `readonly` stops the **field** from pointing to another list. The list's **contents** can still change, so `Add`, `RemoveAll` and `games[index] = ...` keep working.
- The endpoint code is the same; it's just inside the method now.

`Program.cs` becomes:

```csharp
using GameStore.Api.Endpoints;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGamesEndpoints();

app.Run();
```

`app.MapGamesEndpoints()` reads like a method of `WebApplication`, but the compiler turns it into `GamesEndpoints.MapGamesEndpoints(app)`.

### Route groups

Every endpoint repeated `"/games"` in its route pattern, which is easy to get wrong. A **route group** defines the shared **prefix** once, and the endpoints are added to the group:

```csharp
public static void MapGamesEndpoints(this WebApplication app)
{
    var group = app.MapGroup("/games");

    // GET /games
    group.MapGet("/", () => games);

    // GET /games/1
    group.MapGet("/{id}", (int id) => { /* ... */ })
        .WithName(GetGameEndpointName);

    // POST /games
    group.MapPost("/", (CreateGameDto newGame) => { /* ... */ });

    // PUT /games/1
    group.MapPut("/{id}", (int id, UpdateGameDto updatedGame) => { /* ... */ });

    // DELETE /games/1
    group.MapDelete("/{id}", (int id) => { /* ... */ });
}
```

- **`app.MapGroup("/games")`** returns a **`RouteGroupBuilder`**. Endpoints mapped on it get `/games` in front of their pattern.
- `group.MapGet("/", ...)` is still **`GET /games`**, and `group.MapGet("/{id}", ...)` is still **`GET /games/{id}`**. The URLs clients use don't change.
- Things that apply to every endpoint can also be set once on the group.

## Validating the input

### The problem

Send a `POST` with **no `name`**:

```http
POST http://localhost:5269/games
Content-Type: application/json

{
  "genre": "Platformer",
  "price": 59.99,
  "releaseDate": "2023-10-20"
}
```

The API answers `201 Created` and stores a game with `"name": null`. That's **inconsistent data**, and it can cause lots of trouble later. Note that the `string Name` property isn't nullable, but that's only a **compile-time** check: when JSON is deserialized, a missing property just stays `null`.

### Data annotations

The handler could check every property by hand:

```csharp
if (string.IsNullOrEmpty(newGame.Name))
{
    return Results.BadRequest("Name is required");
}
// ...and the same for Genre, Price...
```

That works, but it gets very verbose, in every endpoint. Instead, the **DTO itself declares its validation rules** with **data annotations**, attributes from the **`System.ComponentModel.DataAnnotations`** namespace:

`Dtos/CreateGameDto.cs`:

```csharp
using System.ComponentModel.DataAnnotations;

namespace GameStore.Api.Dtos;

public record CreateGameDto(
    [Required][StringLength(50)] string Name,
    [Required][StringLength(20)] string Genre,
    [Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

| Attribute | Rule |
| --- | --- |
| `[Required]` | The value must be present. For strings, it also rejects empty strings. |
| `[StringLength(50)]` | At most 50 characters. |
| `[Range(1, 100)]` | The value must be between 1 and 100, inclusive. Here it means the price must be positive and at most $100. |

`Dtos/UpdateGameDto.cs` gets the **same rules**, so `PUT` is validated too.

### Turning validation on

The attributes alone don't do anything: the **validation services** have to be registered, in `Program.cs`, on the builder's **`Services`**, the collection of services registered with the app:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddValidation();

var app = builder.Build();
```

**`AddValidation()`** is new in **.NET 10**: it adds built-in validation to **minimal API** endpoints, for every endpoint in the app. Before the handler runs, ASP.NET Core validates its parameters against their data annotations. If anything fails, it returns **`400 Bad Request`** right away, and the handler never runs. No change to the endpoint code is needed.

The request without a name now returns:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{
  "title": "One or more validation errors occurred.",
  "errors": {
    "Name": ["The Name field is required."]
  }
}
```

`errors` lists each invalid **property** with its messages. More than one rule can fail at once. A name over 50 characters with a price of 559:

```json
{
  "title": "One or more validation errors occurred.",
  "errors": {
    "Name": ["The field Name must be a string with a maximum length of 50."],
    "Price": ["The field Price must be between 1 and 100."]
  }
}
```

A `PUT` with `"genre": ""` returns `"Genre": ["The Genre field is required."]`.

## Database support with Entity Framework Core

### Why an ORM

So far the games only live in memory and are lost when the app stops. They should be **persisted** in a database: creating a game inserts it there, and getting games queries it from there.

The problem: the database doesn't speak the API's language. The API is written in **C#**, and a relational database only understands **SQL**. Without help, to get games the C# code has to build a SQL query, send it to the database server, read back the rows, and translate them into the API response. That means:

- learning **SQL**, and learning it well enough to get good performance
- writing lots of **data access code** whose only job is translating between C# and SQL, and handling its errors
- it's **error-prone**: easy to make mistakes mapping one side to the other
- keeping the **C# models in sync with the database tables** by hand

**Object-relational mapping** (**ORM**) solves this. An app built the object-oriented way has objects, like songs, artists and playlists in Spotify, and the database has matching tables. Instead of writing code to map objects to tables every time, you set up a **map** between them once. The program keeps working with **objects**, and a component called an **object-relational mapper** turns objects into table rows and back.

```
 C# objects (Game, Genre)  ◀──── ORM ────▶  Tables (Games, Genres)
```

### Entity Framework Core

.NET has a great ORM: **Entity Framework Core** (**EF Core**), a **lightweight, extensible, open-source and cross-platform** object-relational mapper for .NET. It sits between the REST API and the database server:

```
 REST API  ──▶  EF Core  ──SQL──▶  Database server
           ◀──  objects ◀──rows──
```

Besides mapping .NET objects to tables, it **translates C# data access code into SQL**, and the resulting **data back into objects**. Benefits:

- **No new language:** all data access is done in C#.
- **Minimal data access code:** EF Core does most of it.
- **LINQ** (**Language Integrated Query**) for most queries.
- **Tooling (migrations)** keeps the C# models and the database tables in sync.
- **Change tracking:** it tracks changes to the C# objects at run time, so it knows what to send to the database when saving.
- **Multiple database providers:** the same C# models work with SQL Server, PostgreSQL, SQLite and others.

### The data model

The **data model** is the set of classes whose objects are stored in the database tables. They live in a **`Models`** folder. These classes are also called **entities**.

`Models/Genre.cs`:

```csharp
namespace GameStore.Api.Models;

public class Genre
{
    public int Id { get; set; }

    public required string Name { get; set; }
}
```

`Models/Game.cs`:

```csharp
namespace GameStore.Api.Models;

public class Game
{
    public int Id { get; set; }

    public required string Name { get; set; }

    public Genre? Genre { get; set; }

    public int GenreId { get; set; }

    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

**`required string Name`**: with nullable reference types on, a plain `public string Name { get; set; }` gets a compiler **warning**: nothing guarantees `Name` has a value after the object is created. Three ways to deal with it:

- Initialize it: `= string.Empty;`. But an empty name isn't a real value.
- Make it nullable: `string?`. But a game without a name makes no sense.
- Mark it **`required`**: whoever creates a `Game` **must** set `Name` in the object initializer, or the code doesn't compile. That's what the course uses.

**The genre is now its own entity.** In the DTOs it was a plain string. In the database, genres get their own **table**, so `Genre` is a class and `Game` points to it:

- **`Genre? Genre`**: a **navigation property**, from a game to its genre. It's **nullable** on purpose: often only the genre's **id** is needed, not the whole `Genre` object, and then this stays `null` (for example when the genre isn't loaded from the database in a query).
- **`int GenreId`**: the **foreign key**. The navigation property alone is enough for EF Core to create a foreign key from `Games` to `Genres`, but declaring it explicitly is a good practice:
  - it makes the relationship clear
  - code can use the genre id **without loading the whole genre**, which is more efficient
  - since `int` isn't nullable, every game **must** have a genre: the relationship is **required**, as it should be.

By convention, EF Core makes the **`Id`** property the **primary key**, and `GenreId` (navigation property name + `Id`) the foreign key for `Genre`.

### Installing EF Core for SQLite

EF Core isn't included in ASP.NET Core by default. It comes as **NuGet packages**: libraries distributed as packages. The place to find them is **[nuget.org](https://www.nuget.org)**, the biggest NuGet repository.

EF Core supports many databases through **database providers**. The course uses **SQLite**: it's very lightweight, and the whole database is a single file, which makes it easy to work with while learning EF Core. The SQLite provider is the **`Microsoft.EntityFrameworkCore.Sqlite`** package. Its nuget.org page lists every version and the CLI command to install it.

To install it with the **C# Dev Kit**: Solution Explorer → right-click `GameStore.Api` → **Add NuGet Package...** → search `Microsoft.EntityFrameworkCore.Sqlite` → pick it → pick the version. The app targets .NET 10, so it uses the latest stable 10.x version, **10.0.1**.

The CLI equivalent, inside `GameStore.Api/`:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 10.0.1
```

There's no visual sign it worked, but the package shows up under **Dependencies → Packages** in the Solution Explorer, and as a **`PackageReference`** in `GameStore.Api.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.1" />
</ItemGroup>
```

> **Build warnings NU1902/NU1903.** The EF Core **10.0.1** packages depend on packages with known vulnerabilities, and the build warns about them:
>
> - `Microsoft.EntityFrameworkCore.Sqlite` → **`SQLitePCLRaw.lib.e_sqlite3` 2.1.11**, high severity ([GHSA-2m69-gcr7-jv3q](https://github.com/advisories/GHSA-2m69-gcr7-jv3q))
> - `Microsoft.EntityFrameworkCore.Design` (added later) → **`System.Security.Cryptography.Pkcs` 9.0.0**, high and moderate severity ([GHSA-846f-f764-76mx](https://github.com/advisories/GHSA-846f-f764-76mx), [GHSA-2fmv-rv2c-59x7](https://github.com/advisories/GHSA-2fmv-rv2c-59x7))
>
> The project keeps the versions used in the course. Outside of a course, use the latest 10.0.x patch of the EF Core packages, which depends on fixed versions.

### The DbContext

The **`DbContext`** represents a **session** between the API and the database. It's used both to **query** and to **save** instances of the entities. You can think of it as a combination of the **Unit of Work** and **Repository** patterns.

`Data/GameStoreContext.cs`:

```csharp
using GameStore.Api.Models;
using Microsoft.EntityFrameworkCore;

namespace GameStore.Api.Data;

public class GameStoreContext(DbContextOptions<GameStoreContext> options)
    : DbContext(options)
{
    public DbSet<Game> Games => Set<Game>();

    public DbSet<Genre> Genres => Set<Genre>();
}
```

- **`: DbContext`**: inheriting from EF Core's `DbContext` makes `GameStoreContext` a DbContext.
- **`DbContextOptions<GameStoreContext> options`**: how the context knows **how to connect** to the database. The options carry things like the **database provider** and the **connection string**. The class uses a **primary constructor** (parameters right after the class name) and passes `options` to the base `DbContext` constructor.
- **`DbSet<Game> Games`**: the mapping between the `Game` entity and the **`Games` table**. A `DbSet` is used to query and save games; **LINQ queries** on it are translated into **SQL** against the database. `=> Set<Game>()` makes it a read-only property that returns EF Core's set for `Game`, so there's no setter to call.
- **`DbSet<Genre> Genres`**: the same for genres.

### Registering the DbContext

The DbContext is registered in `Program.cs` so the app can use it. This uses **dependency injection**, explained in [Dependency injection](#dependency-injection).

```csharp
using GameStore.Api.Data;
using GameStore.Api.Endpoints;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddValidation();

var connString = "Data Source=GameStore.db";
builder.Services.AddSqlite<GameStoreContext>(connString);

var app = builder.Build();
```

- **The connection string**: for SQLite, **`Data Source=`** followed by the **database file**. The name can be anything that describes the database; here it's `GameStore.db`. The path is relative to the folder the app runs from, `GameStore.Api/`.
- **`AddSqlite<GameStoreContext>(connString)`** registers `GameStoreContext` with the service container, configured to use the SQLite provider with that connection string.
- Services must be registered **before `builder.Build()`**.

The hard-coded connection string is moved to configuration later, in [Configuration](#configuration).

## Creating the database with migrations

The app can talk to SQLite now, but the database file doesn't exist yet. EF Core **migrations** create it.

A **migration** incrementally updates the database **schema** to keep it in sync with the app's **data model**, while **preserving the data** already in the database. There's no database yet, so the first migration creates the initial schema.

Two things are needed for that.

### 1. The dotnet-ef tool

**`dotnet-ef`** provides the commands that create and run migrations. It's on nuget.org as **`dotnet-ef`**; the course uses the latest stable version, **10.0.1**, and installs it with the command shown on its page:

```bash
dotnet tool install --global dotnet-ef --version 10.0.1
```

It's a **global tool**: it has nothing to do with the current project, and once installed, it's available to every project on the machine. That also means there's **one version per machine**. Since .NET 10, the **`dnx`** command can also run a specific tool version **without installing it**, which avoids replacing a global `dotnet-ef` that other projects use:

```bash
dnx dotnet-ef@10.0.1 -- migrations add InitialCreate --output-dir Data/Migrations
```

Everything after `--` goes to `dotnet-ef`. The commands below are written as `dotnet ef ...`, for the global install.

### 2. The Microsoft.EntityFrameworkCore.Design package

Install **`Microsoft.EntityFrameworkCore.Design`**, version **10.0.1**, in the project (Solution Explorer → **Add NuGet Package...**, or):

```bash
dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.1
```

It's the **tooling brain** of EF Core: it gives `dotnet-ef` what it needs to **find the DbContext**, **build the model**, and **generate migrations** and other code. It's only used at design time, so it's added with **`PrivateAssets="all"`**: it isn't passed on to projects that reference this one.

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.1">
  <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
  <PrivateAssets>all</PrivateAssets>
</PackageReference>
```

### Adding the first migration

Inside `GameStore.Api/`:

```bash
dotnet ef migrations add InitialCreate --output-dir Data/Migrations
```

- **`migrations add InitialCreate`**: create a migration named **`InitialCreate`**, the initial creation of the database.
- **`--output-dir Data/Migrations`**: put the files in **`Data/Migrations`**, next to the other EF Core files. Without it, they go to a `Migrations` folder in the project root.

The tool **builds** the app, then generates three files:

| File | What it is |
| --- | --- |
| `<timestamp>_InitialCreate.cs` | The migration itself: the `Up` and `Down` methods |
| `<timestamp>_InitialCreate.Designer.cs` | Metadata EF Core uses: the model as it was when the migration was created |
| `GameStoreContextModelSnapshot.cs` | A snapshot of the **current** model. EF Core compares it to the model when adding the next migration, to find what changed |

The **timestamp** in the name is the date and time the migration was generated (`20261210000228` here), so migrations sort in the order they were created.

`InitialCreate` is a class that inherits from **`Migration`** and has two methods:

**`Up`** takes the database from its current state **to the new one**:

```csharp
migrationBuilder.CreateTable(
    name: "Genres",
    columns: table => new
    {
        Id = table.Column<int>(type: "INTEGER", nullable: false)
            .Annotation("Sqlite:Autoincrement", true),
        Name = table.Column<string>(type: "TEXT", nullable: false)
    },
    constraints: table =>
    {
        table.PrimaryKey("PK_Genres", x => x.Id);
    });

migrationBuilder.CreateTable(
    name: "Games",
    columns: table => new
    {
        Id = table.Column<int>(type: "INTEGER", nullable: false)
            .Annotation("Sqlite:Autoincrement", true),
        Name = table.Column<string>(type: "TEXT", nullable: false),
        GenreId = table.Column<int>(type: "INTEGER", nullable: false),
        Price = table.Column<decimal>(type: "TEXT", nullable: false),
        ReleaseDate = table.Column<DateOnly>(type: "TEXT", nullable: false)
    },
    constraints: table =>
    {
        table.PrimaryKey("PK_Games", x => x.Id);
        table.ForeignKey(
            name: "FK_Games_Genres_GenreId",
            column: x => x.GenreId,
            principalTable: "Genres",
            principalColumn: "Id",
            onDelete: ReferentialAction.Cascade);
    });

migrationBuilder.CreateIndex(
    name: "IX_Games_GenreId",
    table: "Games",
    column: "GenreId");
```

- The **`Genres`** table is created first, with its **primary key**, because `Games` points to it.
- The **`Games`** table has a column for each property of the `Game` model, with **SQLite data types**. SQLite has only a few storage types, so `decimal` and `DateOnly` are stored as **`TEXT`**, and EF Core converts them back when reading.
- **`FK_Games_Genres_GenreId`**: the **foreign key** from `Games.GenreId` to `Genres.Id`. **`ReferentialAction.Cascade`** means deleting a genre also deletes its games. That's EF Core's default for a **required** relationship.
- **`IX_Games_GenreId`**: an **index** on the foreign key column, so finding a genre's games is fast.

**`Down`** takes the database **back to the previous state**, if the migration is ever removed. It drops `Games` first, then `Genres`, the reverse order, because `Games` depends on `Genres`:

```csharp
migrationBuilder.DropTable(name: "Games");
migrationBuilder.DropTable(name: "Genres");
```

### Applying the migration

```bash
dotnet ef database update
```

This runs the pending migrations' `Up` code against the database, creating it if it doesn't exist. The output shows the SQL EF Core runs:

- **`__EFMigrationsHistory`**: a table that records which migrations have been applied, so the next update knows where to start.
- **`__EFMigrationsLock`**: new in EF Core 9 and later. It stops two processes from migrating the same database at the same time.
- `CREATE TABLE "Genres"`, `CREATE TABLE "Games"` and `CREATE INDEX "IX_Games_GenreId"`: the migration itself.
- An `INSERT INTO "__EFMigrationsHistory"` that records `InitialCreate` as applied.

The database file, **`GameStore.Api/GameStore.db`**, now exists. It's in `.gitignore`: it's generated, and each machine creates its own.

### Exploring the database in VS Code

The **SQLite** extension (by **alexcvzz**) is a simple way to look at a SQLite database:

1. Install **SQLite** from the Extensions view.
2. In the File Explorer, right-click **`GameStore.db`** → **Open Database**.
3. A **SQLITE EXPLORER** section appears at the bottom of the Explorer. Expand the database to see the tables and their columns.
4. Click the **▶** next to a table to see its rows.

`__EFMigrationsHistory` has one row: the migration id (`20261210000228_InitialCreate`) and the EF Core version that applied it (`10.0.1`). `Genres` has `Id` and `Name`; `Games` has all the game columns.

### Applying migrations on startup

Running `dotnet ef database update` after every new migration gets repetitive. For **local development**, the app can apply any pending migrations itself when it starts.

`Data/DataExtensions.cs`, another static class with an extension method on `WebApplication`:

```csharp
using Microsoft.EntityFrameworkCore;

namespace GameStore.Api.Data;

public static class DataExtensions
{
    public static void MigrateDb(this WebApplication app)
    {
        using var scope = app.Services.CreateScope();
        var dbContext = scope.ServiceProvider
                             .GetRequiredService<GameStoreContext>();
        dbContext.Database.Migrate();
    }
}
```

- **`app.Services.CreateScope()`** creates a **scope**. The DbContext is registered as a **scoped** service (see [Service lifetimes](#service-lifetimes)), and scoped services can only be resolved inside a scope. Normally each HTTP request is a scope; at startup there's no request, so the code creates one. **`using`** disposes the scope, and the DbContext with it, at the end of the method.
- **`GetRequiredService<GameStoreContext>()`** gets a `GameStoreContext` instance from the scope's service provider. It throws if the service isn't registered.
- **`dbContext.Database.Migrate()`** applies every **pending** migration, creating the database if it doesn't exist. Migrations already applied, according to `__EFMigrationsHistory`, are skipped.

In `Program.cs`, it runs after the app is built and before `app.Run()`:

```csharp
var app = builder.Build();

app.MapGamesEndpoints();

app.MigrateDb();

app.Run();
```

To check it: delete `GameStore.db` and run `dotnet run`. The database file is created again on startup. From now on, adding a migration is enough: it's applied the next time the app starts.

This is handy for local development. In production, migrations are usually applied as a separate, controlled step of the deployment, not by every app instance on startup.

### Less EF Core logging

Every time migrations run, EF Core logs each SQL command it executes. It's useful to see what happens behind the scenes, but too noisy to read on every run.

How much each part of .NET and ASP.NET Core logs is controlled by **log levels**, in `appsettings.json`. Each key under `LogLevel` is a **category** (usually a namespace), and the value is the **minimum level** logged for it:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

- **`Default`**: the level for every category not listed, `Information`.
- **`Microsoft.AspNetCore`**: ASP.NET Core's own libraries only log `Warning` and above.
- **`Microsoft.EntityFrameworkCore.Database.Command`**: the category EF Core uses to log the SQL commands it runs. At **`Warning`**, only `Warning`, `Error` and `Critical` messages show up; the `Information` messages with each SQL command don't.

The levels, from most to least detailed: `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical` (and `None` to turn logging off).

`appsettings.Development.json` also has a `Logging` section, which wins in Development for the keys it sets. It doesn't set this category, so the value from `appsettings.json` applies.

Deleting `GameStore.db` and running the app again: the migration still runs and creates the database, but the SQL statements aren't in the console anymore. That's also why SQLite is handy for learning: to start over, delete one file.

## Seeding the genres

The **`Genres`** table starts **empty**. Every game needs a genre (the foreign key requires it), so no game could be created. The course doesn't add endpoints to manage genres, so instead the database is **seeded** with a few genres when the app starts.

`AddSqlite` takes an optional **`optionsAction`**: a delegate that configures the DbContext options. One of them is **`UseSeeding`**:

```csharp
using GameStore.Api.Models;

// ...

var connString = "Data Source=GameStore.db";
builder.Services.AddSqlite<GameStoreContext>(
    connString,
    optionsAction: options => options.UseSeeding((context, _) =>
    {
        if (!context.Set<Genre>().Any())
        {
            context.Set<Genre>().AddRange(
                new Genre { Name = "Fighting" },
                new Genre { Name = "RPG" },
                new Genre { Name = "Platformer" },
                new Genre { Name = "Racing" },
                new Genre { Name = "Sports" }
            );

            context.SaveChanges();
        }
    })
);
```

- **`UseSeeding`** (EF Core 9 and later) registers a function that EF Core runs **every time `Migrate()`** (or `EnsureCreated()`) is called, right after the migrations, so on **every app startup** here.
- It receives the **DbContext** (`context`) and a second parameter, a `bool` that says whether migrations made changes to the schema. It isn't needed here, so it's **discarded** with **`_`**.
- **`context.Set<Genre>()`** gets the `DbSet<Genre>`. The seeding function receives a plain `DbContext`, not a `GameStoreContext`, so the `Genres` property isn't available.
- **`if (!...Any())`**: since the function runs on every startup, it only adds genres when the table is **empty**. Without this check, every start would add five more.
- **`AddRange`** tells EF Core to track the new genres; **`SaveChanges()`** actually inserts them.

After a run, `Genres` has five rows, with ids **1** (Fighting) to **5** (Sports). Restarting the app keeps it at five.

**`UseAsyncSeeding`.** `UseSeeding` is used by the **synchronous** `Migrate()`. The **asynchronous** `MigrateAsync()` uses a separate function registered with **`UseAsyncSeeding`**. EF Core recommends registering **both**, with the same logic, so seeding works whichever one runs, including the EF Core tools.

### Moving the database setup out of Program.cs

The connection string and the seeding logic make `Program.cs` long and harder to read. They move to a new extension method in **`Data/DataExtensions.cs`**, next to `MigrateDb`, so `Program.cs` only needs one line:

```csharp
public static void AddGameStoreDb(this WebApplicationBuilder builder)
{
    var connString = "Data Source=GameStore.db";
    builder.Services.AddSqlite<GameStoreContext>(
        connString,
        optionsAction: options => options.UseSeeding((context, _) =>
        {
            // ...same seeding logic
        })
    );
}
```

This one extends **`WebApplicationBuilder`**, the type of `builder`, because it registers services. `MigrateDb` extends `WebApplication`, because it runs after the app is built.

`Program.cs`:

```csharp
using GameStore.Api.Data;
using GameStore.Api.Endpoints;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddValidation();
builder.AddGameStoreDb();

var app = builder.Build();

app.MapGamesEndpoints();

app.MigrateDb();

app.Run();
```

The `using GameStore.Api.Models;` directive isn't needed in `Program.cs` anymore. In VS Code, `Ctrl+.` (`Cmd+.`) on a `using` → **Remove unnecessary usings** cleans them up.

## Configuration

### Why not hard-code the connection string

The connection string is hard-coded in C#. When the API moves to another environment, like a cloud deployment, the connection string will be different, and the code would need to change for each environment, then change back for local development. That's error-prone.

### Configuration sources

ASP.NET Core reads configuration from **configuration sources**. One of the most popular, especially for local development, is **`appsettings.json`**, which holds all sorts of settings as JSON. Others include:

- **command-line arguments**
- **environment variables**
- **user secrets** (the Secret Manager)
- cloud sources like **Azure Key Vault**

The runtime **combines** every available source into a single configuration object, which implements **`IConfiguration`**. The API reads from it without knowing where each value came from. When the same key is in more than one source, the source added **later wins**. In a default app the order is: `appsettings.json`, then `appsettings.{Environment}.json`, then user secrets (in Development), then environment variables, then command-line arguments.

**Never store credentials in `appsettings.json`.** It's committed with the code. Keeping the SQLite connection string there is fine only because it has **no credentials**. For a database server that needs a user and password, use **user secrets** for local development, and a secure source like environment variables or Azure Key Vault elsewhere.

### Reading the connection string

`appsettings.json` has a well-known section for connection strings, **`ConnectionStrings`**. Each one is a key-value pair; the key here is **`GameStore`**:

```json
{
  "Logging": { ... },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "GameStore": "Data Source=GameStore.db"
  }
}
```

In `AddGameStoreDb`, the hard-coded string is replaced with:

```csharp
var connString = builder.Configuration.GetConnectionString("GameStore");
```

**`builder.Configuration`** is the combined `IConfiguration`. **`GetConnectionString("GameStore")`** reads the key `GameStore` inside `ConnectionStrings`. It's a shortcut for `builder.Configuration["ConnectionStrings:GameStore"]`. With a breakpoint on the next line and **F5**, hovering over `connString` shows the value read from `appsettings.json`.

### Overriding it with an environment variable

The same code can now get a different value in another environment, without changing any C#. For example, with an **environment variable**.

The name follows the configuration **hierarchy**: the section, **two underscores** (`__`), then the key. `ConnectionStrings:GameStore` becomes **`ConnectionStrings__GameStore`**. (`:` also works on some platforms, but `__` works everywhere.)

To pretend this is production with a different database, in PowerShell (used in the course):

```powershell
$env:ConnectionStrings__GameStore = "Data Source=GameStoreProduction.db"
dotnet run
```

In bash or zsh (macOS, Linux):

```bash
export ConnectionStrings__GameStore="Data Source=GameStoreProduction.db"
dotnet run
```

A new **`GameStoreProduction.db`** file is created, and the migrations and seeding run on it: environment variables come after `appsettings.json`, so their value wins.

The variable only lives in **that terminal session**. Close the terminal (or run `unset ConnectionStrings__GameStore` / `Remove-Item Env:ConnectionStrings__GameStore`), and `dotnet run` uses `GameStore.db` from `appsettings.json` again. Delete `GameStoreProduction.db` afterwards.

This is what makes the configuration system powerful: the code reading the value is the same everywhere; only where the value comes from changes.

## Dependency injection

### The problem

Take two classes, `MyService` and `MyLogger`. `MyService` calls `MyLogger.LogThis(...)` to write messages to a file whenever it does something important. Since `MyService` uses `MyLogger`, **`MyLogger` is a dependency of `MyService`**.

Without dependency injection, `MyService` creates its own `MyLogger`:

```csharp
public class MyService
{
    private readonly MyLogger logger;

    public MyService()
    {
        logger = new MyLogger();
    }

    public void DoSomething()
    {
        logger.LogThis("I'm doing something");
    }
}
```

Now the authors of `MyLogger` change its constructor to require a `MyFileWriter`, which defines the output file:

```csharp
public MyService()
{
    logger = new MyLogger(new MyFileWriter("output.log"));
}
```

That small change shows the problems:

- **Tight coupling:** whenever `MyLogger` changes, `MyService` has to change too.
- **`MyService` has to know how to build and configure `MyLogger`**, including which file to write to.
- **Hard to test:** a unit test can't replace `MyLogger` with a mock or stub, so every test writes a real log file. That slows tests down, and assumes they can write files at all.

### Injecting the dependency

With **dependency injection**, `MyService` doesn't create `MyLogger`. It **receives** it as a **constructor parameter**:

```csharp
public class MyService(MyLogger logger)
{
    public void DoSomething()
    {
        logger.LogThis("I'm doing something");
    }
}
```

`MyService` doesn't know how to build or configure the logger. It just receives one and uses it.

So who creates it? ASP.NET Core has a **service container**, **`IServiceProvider`**:

1. On **startup**, usually in `Program.cs`, the app **registers** `MyLogger` and its other dependencies with the container.
2. When a request arrives and the app needs a `MyService`, the container sees its dependencies, then **resolves**, **constructs** and **injects** them into a new `MyService` through its constructor.

```
 Program.cs:  builder.Services.AddScoped<MyLogger>();   ── register
 Request:     IServiceProvider ── new MyLogger(...) ──▶ new MyService(logger)
```

Benefits:

- `MyService` **isn't affected by changes** to its dependencies. `MyLogger`'s constructor can change any number of times.
- `MyService` doesn't create or configure `MyLogger`.
- Tests can pass in a fake logger.
- With **minimal APIs**, dependencies can also be injected as **parameters of the endpoint handlers**, which is how the endpoints get the DbContext below.

### Service lifetimes

When should the container create a **new** instance, and when should it **reuse** one? If a second request arrives, does it get the same `MyLogger`? What if another service in the same request also needs `MyLogger`?

That's the **service lifetime**: how long each instance lives. There are three:

| Lifetime | Registered with | Instances |
| --- | --- | --- |
| **Transient** | `AddTransient` | A **new** instance **every time** one is requested |
| **Scoped** | `AddScoped` | **One per HTTP request**, shared by everything in that request |
| **Singleton** | `AddSingleton` | **One for the whole app**, shared by every request |

**Scoped** is the one that matters here, because it's how the DbContext is registered. Say `MyLogger` keeps some state that has to be shared by every class taking part in one HTTP request. Registering it with **`AddScoped<MyLogger>()`** gives:

- When a request arrives, the container creates a new `MyLogger` and injects it into `MyService`.
- Any **other service in the same request** that needs `MyLogger` gets **the same instance**.
- A **new request** gets a **brand-new** `MyLogger`, unrelated to the previous one.

So scoped services are **created once per HTTP request and reused within it**.

### The DbContext is scoped

`AddSqlite<GameStoreContext>(...)` in `AddGameStoreDb` is where the DbContext is registered with the service container. It registers it with a **scoped** lifetime, the same as this would:

```csharp
builder.Services.AddScoped<GameStoreContext>();
```

(`AddSqlite` also configures the DbContext options with the SQLite provider and connection string, which `AddScoped` alone wouldn't.)

So every time an endpoint runs, a **new `GameStoreContext`** is created for that request, and it's **disposed** when the request ends. Why scoped and not singleton or transient?

- **Database connections are limited and relatively expensive.** A short-lived context opens and closes its connections efficiently.
- **The DbContext isn't thread-safe.** A single instance shared by concurrent requests would cause concurrency issues.
- **One context per request is one unit of work:** easier to manage transactions and keep data consistent, without other requests interfering.
- **Memory:** a context tracks the entities it loads. A long-lived one would keep tracking more and more of them. A short-lived one keeps memory low, which can also improve performance.

## Using the database in the endpoints

### POST /games: saving to the database

To use the DbContext in an endpoint, add it as a **parameter of the handler**. The service container resolves, constructs and injects a new `GameStoreContext` (one per request, since it's scoped):

```csharp
// POST /games
group.MapPost("/", (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = new()
    {
        Name = newGame.Name,
        GenreId = newGame.GenreId,
        Price = newGame.Price,
        ReleaseDate = newGame.ReleaseDate
    };

    dbContext.Games.Add(game);
    dbContext.SaveChanges();

    GameDetailsDto gameDto = new(
        game.Id,
        game.Name,
        game.GenreId,
        game.Price,
        game.ReleaseDate
    );

    return Results.CreatedAtRoute(GetGameEndpointName, new { id = gameDto.Id }, gameDto);
});
```

ASP.NET Core tells the two parameters apart: `CreateGameDto` comes from the **body**, and `GameStoreContext` is a **registered service**, so it comes from the **container**.

#### The game is now an entity

The handler creates a **`Game`** (the model stored in the database) instead of a `GameDto`:

- **`Id` isn't set.** The database generates it when the game is inserted (SQLite's `AUTOINCREMENT` on the primary key, as in the migration).
- **`Name` must be set** in the initializer, because it's `required`.
- **`GenreId`** is set, not the `Genre` navigation property: the id is all the foreign key needs.

#### The DTO sends a genre id now

`CreateGameDto` had a `string Genre`. That doesn't work with the database: when the frontend creates a game, the user picks a genre from a list, and the frontend sends that genre's **id**. So `Genre` becomes **`GenreId`**:

```csharp
public record CreateGameDto(
    [Required][StringLength(50)] string Name,
    [Range(1, 50)] int GenreId,
    [Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

**`[Range(1, 50)]`** allows up to 50 genres to start with. An `int` always has a value (0 when the JSON leaves it out), so `[Required]` wouldn't catch a missing genre; `Range` starting at 1 does.

#### Add and SaveChanges

- **`dbContext.Games.Add(game)`** doesn't send anything to the database. It asks EF Core's **change tracker** to start tracking the game as one to **insert**.
- **`dbContext.SaveChanges()`** translates every pending change in the change tracker into **SQL** (an `INSERT` here) and runs it. After it returns, **`game.Id` holds the id the database generated**.

#### Don't return the entity

`CreatedAtRoute` was returning the game. Now `game` is the **internal model**, the shape the database uses. As a good practice, **never expose the internal details of the system to clients**: if the entity were returned, any change to the data model would break the clients. The API returns a **DTO** instead, keeping the contract stable while the data model stays flexible.

`GameDto` doesn't fit, since it has the genre as a `string`. So there's a new DTO, `Dtos/GameDetailsDto.cs`, with the genre **id**:

```csharp
namespace GameStore.Api.Dtos;

public record GameDetailsDto(
    int Id,
    string Name,
    int GenreId,
    decimal Price,
    DateOnly ReleaseDate
);
```

The `GameDetailsDto` is built from the saved `game`, after `SaveChanges`, so it has the generated id, and it's used for both the route values and the body of the `201 Created` response.

#### Trying it

The `POST` request in `games.http` now sends a **`genreId`**. To find the id, open the `Genres` table in the SQLite Explorer: **Platformer** is **3**.

```http
POST http://localhost:5269/games
Content-Type: application/json

{
  "name": "Super Mario Bros. Wonder",
  "genreId": 3,
  "price": 59.99,
  "releaseDate": "2023-10-20"
}
```

```http
HTTP/1.1 201 Created
Location: http://localhost:5269/games/1

{ "id": 1, "name": "Super Mario Bros. Wonder", "genreId": 3, "price": 59.99, "releaseDate": "2023-10-20" }
```

The **`id`** came from **SQLite**: most databases generate ids for new rows by following a sequence. The game shows up in the `Games` table in the SQLite Explorer.

## Asynchronous programming

### Making breakfast

Making breakfast **synchronously**: heat the pan, then fry the eggs; when the eggs are done, toast the bread; when the bread is done, spread jam or peanut butter on it; finally pour the orange juice. Each task starts only after the previous one is finished. About **30 minutes**.

On a busy weekday you'd do it differently: start heating the pan, and **while** it heats, start toasting the bread, and while both happen, pour the juice. When the pan is hot, go back and fry the eggs; when the toast pops, go back and spread the jam. About **15 minutes**.

- **Synchronous:** a new task doesn't start until the previous one is complete.
- **Asynchronous:** you don't wait for a task to complete before starting the next one. You start as many tasks as you can, and turn back to each one when it's ready to continue.

### In a web server

ASP.NET Core can work the same way. When a request arrives, the endpoint starts handling it **asynchronously**, so the web server (the cook) is free to handle the **next request** right away:

1. The endpoint starts an asynchronous call to the DbContext, which asynchronously requests data from the database.
2. Meanwhile, the server is already handling other requests, also asynchronously.
3. When the database returns the data, the DbContext **resumes** and hands it to the endpoint, which resumes too, turns the entities into DTOs, and sends the response.

Benefits:

- **Performance and responsiveness:** callers aren't blocked; the server's resources are freed to do other work.
- **Scalability:** the app handles many requests and users at once without getting stuck waiting for **I/O** (database, network, files).
- **Simple code:** **`Task`** objects with the **`async`** and **`await`** keywords make asynchronous code read almost like synchronous code, without dealing with threads and callbacks directly.

### Why it matters in the endpoints

Each request runs on a **thread** from the .NET **thread pool**. When the handler runs synchronously, that thread is **held** until the handler finishes, even while it's only **waiting**.

`dbContext.SaveChanges()` is the line that talks to the database: it leaves the .NET process to reach an **external resource**. Locally that's fast, but in production the database could be in the cloud and take a while to answer. During that wait, the thread does nothing, yet can't be used for anything else.

### Async methods and Task

Methods like this usually have an **async version**, named with the **`Async`** suffix:

| Method | Returns |
| --- | --- |
| `SaveChanges()` | `int`: the number of rows written |
| `SaveChangesAsync()` | **`Task<int>`**: a task that completes with that number |

A **`Task`** represents work that's **in progress**. Calling `SaveChangesAsync()` **starts** the work and returns the task **right away**, without waiting for it. If the code just continued, it would build and return the response **before** the game was saved.

The old way to continue after a task was **`ContinueWith`**:

```csharp
dbContext.SaveChangesAsync().ContinueWith(task =>
{
    // the rest of the logic, once the save is done
});
```

The much better syntax is **`async`** and **`await`**:

```csharp
// POST /games
group.MapPost("/", async (CreateGameDto newGame, GameStoreContext dbContext) =>
{
    Game game = new() { /* ... */ };

    dbContext.Games.Add(game);
    await dbContext.SaveChangesAsync();

    // ...build the GameDetailsDto and return CreatedAtRoute
});
```

- **`await`** says: wait for this task to complete **without blocking the thread**. While the database works, the thread goes back to the thread pool and can serve other requests. When the task completes, the method **resumes** on the next line, possibly on a different thread.
- **`async`** on the handler is required to use `await` inside it. It tells the compiler the handler runs asynchronously; its return type becomes a `Task` (here `Task<IResult>`).

**Best practice:** when a method does I/O, look for its **`...Async`** version and use it with **`async`/`await`**.

### GET /games/{id}: reading from the database

```csharp
// GET /games/1
group.MapGet("/{id}", async (int id, GameStoreContext dbContext) =>
{
    var game = await dbContext.Games.FindAsync(id);

    return game is null ? Results.NotFound() : Results.Ok(
        new GameDetailsDto(
            game.Id,
            game.Name,
            game.GenreId,
            game.Price,
            game.ReleaseDate
        )
    );
})
.WithName(GetGameEndpointName);
```

- The DbContext is injected, and the handler is **`async`**.
- **`FindAsync(id)`** looks a game up by its **primary key**. It returns `null` when there's no such game, so the `404 Not Found` logic stays the same. (`FindAsync` first checks the games the context is already tracking, and only queries the database if it doesn't find it there.)
- The response is a **`GameDetailsDto`**, not the `Game` entity, for the same reason as in `POST`: don't expose the internal model.

```http
GET http://localhost:5269/games/1
```

```http
HTTP/1.1 200 OK

{ "id": 1, "name": "Super Mario Bros. Wonder", "genreId": 3, "price": 59.99, "releaseDate": "2023-10-20" }
```

### GET /games: querying all games

```csharp
// GET /games
group.MapGet("/", async (GameStoreContext dbContext)
    => await dbContext.Games
                      .Include(game => game.Genre)
                      .Select(game => new GameSummaryDto(
                          game.Id,
                          game.Name,
                          game.Genre!.Name,
                          game.Price,
                          game.ReleaseDate
                      ))
                      .AsNoTracking()
                      .ToListAsync());
```

This is a **LINQ query**, which EF Core translates into one SQL query:

- **`.Select(...)`** **projects** each `Game` entity into the DTO to return, so the internal model isn't exposed.
- **`game.Genre!.Name`**: this list returns the genre's **name**, not its id. The frontend shows games in a table and only needs the genre as text. It gets it through the **`Genre` navigation property**.
- **`.AsNoTracking()`**: by default EF Core **tracks** every entity it returns, in case the code changes them and saves them back. Here the results are only read and returned, so tracking is wasted work. Turning it off makes the query **faster** and uses less memory.
- **`.ToListAsync()`**: runs the query **asynchronously** and returns a **`Task<List<GameSummaryDto>>`**. Without it, the query is an `IQueryable` that hasn't run yet. It needs `using Microsoft.EntityFrameworkCore;`.

#### Include and the navigation property

**`.Include(game => game.Genre)`** asks EF Core to also **load the related genre** when it loads games. Without it, a query that returns `Game` **entities** leaves `game.Genre` as `null`, and reading `game.Genre.Name` would throw a `NullReferenceException`.

When a query **projects with `Select`**, as here, EF Core sees `game.Genre!.Name` in the projection and adds the **`JOIN`** to `Genres` itself, so the genre's name is loaded even without `Include`. In a projection, `Include` is **ignored**. It matters when the query returns the entities themselves.

#### The null-forgiving operator

`Genre` is declared **nullable** (`Genre?`) on purpose: many queries only need `GenreId` (like `GET /games/{id}`, and creating a game in `POST`). So the compiler warns that `game.Genre.Name` might be dereferencing `null`. Here the genre **is** loaded, so the warning can be silenced with the **null-forgiving operator**, **`!`**: `game.Genre!.Name` tells the compiler "this isn't null here". It only affects the compiler's warning; it doesn't check anything at run time.

#### GameDto becomes GameSummaryDto

With `GameDetailsDto` around, the name `GameDto` isn't clear anymore. It's renamed to **`GameSummaryDto`**: the **summary** of a game used in the list, with the genre's **name**. `GameDetailsDto` has the **details** of one game, with the genre's **id**, for the edit screen.

In VS Code: rename the file in the Explorer, then put the cursor on the record name and press **F2** to rename it everywhere it's used.

```csharp
namespace GameStore.Api.Dtos;

public record GameSummaryDto(
    int Id,
    string Name,
    string Genre,
    decimal Price,
    DateOnly ReleaseDate
);
```

#### Trying it

`games.http` gets a second `POST`, for **Street Fighter II** with `"genreId": 1` (Fighting). After creating both games:

```http
GET http://localhost:5269/games
```

```http
HTTP/1.1 200 OK

[
  { "id": 1, "name": "Super Mario Bros. Wonder", "genre": "Platformer", "price": 59.99, "releaseDate": "2023-10-20" },
  { "id": 2, "name": "Street Fighter II", "genre": "Fighting", "price": 19.99, "releaseDate": "1992-07-15" }
]
```

The `Games` table only stores **genre ids**, but the response has the genre **names**, from the `Genres` table.

### PUT /games/{id}: updating in the database

`UpdateGameDto` gets the same change as `CreateGameDto`: the genre is sent as an id.

```csharp
public record UpdateGameDto(
    [Required][StringLength(50)] string Name,
    [Range(1, 50)] int GenreId,
    [Range(1, 100)] decimal Price,
    DateOnly ReleaseDate
);
```

```csharp
// PUT /games/1
group.MapPut("/{id}", async (int id, UpdateGameDto updatedGame, GameStoreContext dbContext) =>
{
    var existingGame = await dbContext.Games.FindAsync(id);

    if (existingGame is null)
    {
        return Results.NotFound();
    }

    existingGame.Name = updatedGame.Name;
    existingGame.GenreId = updatedGame.GenreId;
    existingGame.Price = updatedGame.Price;
    existingGame.ReleaseDate = updatedGame.ReleaseDate;

    await dbContext.SaveChangesAsync();

    return Results.NoContent();
});
```

- **`FindAsync(id)`** loads the game, or returns `null` → **`404 Not Found`**.
- The loaded game is **tracked** by the DbContext. Setting its properties marks them as **modified** in the change tracker.
- **`SaveChangesAsync()`** turns those changes into an **`UPDATE`** statement and runs it.

```http
PUT http://localhost:5269/games/2
Content-Type: application/json

{
  "name": "Street Fighter II Turbo",
  "genreId": 1,
  "price": 29.99,
  "releaseDate": "1992-07-15"
}
```

The response is `204 No Content`, and `GET /games/2` returns the new name and price. (`games.http` now targets game **2** in the get-by-id and update requests.)

### DELETE /games/{id}: deleting from the database

```csharp
// DELETE /games/1
group.MapDelete("/{id}", async (int id, GameStoreContext dbContext) =>
{
    await dbContext.Games
                   .Where(game => game.Id == id)
                   .ExecuteDeleteAsync();

    return Results.NoContent();
});
```

- **`.Where(game => game.Id == id)`** filters the games down to the one to delete.
- **`.ExecuteDeleteAsync()`** runs a **`DELETE`** statement for every row that matches the filter, **directly in the database**. This is a **bulk delete**.

It's efficient: a **single round trip** to the database. The other way, loading the game with `FindAsync`, calling `Remove`, then `SaveChangesAsync`, takes two. There's **no `SaveChangesAsync`** call: `ExecuteDeleteAsync` runs right away and doesn't go through the change tracker. After the line runs, the game is gone, if it ever existed.

Like before, `204 No Content` is returned whether or not the game existed.

To try it without losing a real game, create a **test game** with the `POST` request, delete it (it got id **3** here), then `GET /games/3` returns `404 Not Found`.

```http
DELETE http://localhost:5269/games/3
```

### Removing the in-memory list

Every endpoint now uses the database, so the `games` list at the top of `GamesEndpoints` isn't used anymore and is deleted. The class only has the `GetGameEndpointName` constant and the `MapGamesEndpoints` method. The games CRUD API is complete:

| Endpoint | Database operation |
| --- | --- |
| `GET /games` | Query with `Select` + `AsNoTracking` + `ToListAsync` |
| `GET /games/{id}` | `FindAsync` |
| `POST /games` | `Add` + `SaveChangesAsync` |
| `PUT /games/{id}` | `FindAsync`, set the properties, `SaveChangesAsync` |
| `DELETE /games/{id}` | `Where` + `ExecuteDeleteAsync` |

## The genres endpoint

The frontend also needs the **list of genres**, so the user can pick one on the game creation screen. That's one more endpoint, using everything from the course.

`Dtos/GenreDto.cs`:

```csharp
namespace GameStore.Api.Dtos;

public record GenreDto(
    int Id,
    string Name
);
```

`Endpoints/GenresEndpoints.cs`:

```csharp
using GameStore.Api.Data;
using GameStore.Api.Dtos;
using Microsoft.EntityFrameworkCore;

namespace GameStore.Api.Endpoints;

public static class GenresEndpoints
{
    public static void MapGenresEndpoints(this WebApplication app)
    {
        var group = app.MapGroup("/genres");

        // GET /genres
        group.MapGet("/", async (GameStoreContext dbContext)
            => await dbContext.Genres
                              .Select(genre => new GenreDto(genre.Id, genre.Name))
                              .AsNoTracking()
                              .ToListAsync());
    }
}
```

- A **static class** with an **extension method** on `WebApplication`, like `GamesEndpoints`.
- A **route group** for `/genres`. It only has one endpoint, but following the same convention keeps both files consistent and makes it easy to add more.
- The DbContext is **injected**, the handler is **`async`**, the genres are **projected** into DTOs, **not tracked**, and read with **`ToListAsync`**.

In `Program.cs`, after the games endpoints:

```csharp
app.MapGamesEndpoints();
app.MapGenresEndpoints();
```

The last request in `games.http`:

```http
GET http://localhost:5269/genres
```

```http
HTTP/1.1 200 OK

[
  { "id": 1, "name": "Fighting" },
  { "id": 2, "name": "RPG" },
  { "id": 3, "name": "Platformer" },
  { "id": 4, "name": "Racing" },
  { "id": 5, "name": "Sports" }
]
```

The backend API is complete:

| Endpoint | Response |
| --- | --- |
| `GET /games` | `200 OK` + `GameSummaryDto[]` |
| `GET /games/{id}` | `200 OK` + `GameDetailsDto`, or `404 Not Found` |
| `POST /games` | `201 Created` + `GameDetailsDto` + `Location`, or `400 Bad Request` |
| `PUT /games/{id}` | `204 No Content`, `404 Not Found` or `400 Bad Request` |
| `DELETE /games/{id}` | `204 No Content` |
| `GET /genres` | `200 OK` + `GenreDto[]` |

## Connecting the React frontend

The course closes by showing the API powering a real, modern UI: a small **React** app Julio prepared, **`GameStore.React`**, which sits next to `GameStore.Api` in his workspace. The course doesn't go into how the React app works, only how to point it at the API. That app isn't part of this repository.

### The Vite proxy

The React app runs on the **Vite** dev server. Its configuration, **`vite.config.ts`**, has a **proxy**: whenever a component calls the backend, it calls **`/api/...`**, and Vite forwards it to the backend URL, **removing the `/api` prefix**. The course doesn't show the whole file; a Vite proxy that does this looks like:

```ts
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:5269',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    },
  },
},
```

So **`/api/games`** in the browser reaches **`http://localhost:5269/games`**. The `target` is the API's **`applicationUrl`** from the `http` profile in `launchSettings.json`. Because the browser only talks to the Vite server (same origin), the API doesn't need **CORS** for local development.

### Running both

Two terminals:

```bash
# terminal 1: the API
cd GameStore.Api
dotnet run
```

```bash
# terminal 2: the React app (Node.js)
cd GameStore.React
npm run dev
```

Vite prints its local URL, **`http://localhost:5173`**. Opening it shows the games created earlier with REST Client: the home page loads them from `GET /games`.

### Watching the calls

In the browser, **F12** opens the developer tools. In the **Network** tab, the **Fetch/XHR** filter shows only the calls the frontend makes to the backend with **`fetch`** (JavaScript's API for calling external services):

- Loading the page: **`GET /api/games`** → `200`.
- **New Game** opens the form and calls **`GET /api/genres`** to fill the genre list.
- Saving a new game (say **Astro Bot**, Platformer, released 2024-09-06): **`POST /api/games`** → **`201 Created`**, the same response REST Client got.
- Editing a game (renaming Street Fighter II Turbo, changing its price): **`PUT /api/games/{id}`** → `204`.
- Deleting a game: **`DELETE /api/games/{id}`** → `204`.

A full-stack app, powered by the .NET API and a React frontend.

## Where to go from here

- **Code organization:** everything is in one project. In big apps, a **vertical slice architecture** keeps each feature clean and isolated.
- **Authentication and authorization:** securing the API, for example with **Microsoft Entra ID**, common in enterprise organizations.
- **Integration testing:** testing the endpoints the way real requests hit them.
- **Containers and the cloud:** containerizing the app and deploying it to **Azure**.
- **Full stack:** a modern React frontend end to end.
