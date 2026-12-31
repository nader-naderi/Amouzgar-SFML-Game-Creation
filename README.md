# Advanced C# and Game Programming with SFML

An Amouzgar teaching-oriented C# prototype demonstrating how to structure a simple game loop and component-based engine using SFML.Net. Intended as a learning example rather than a complete game.

## Source structure

- `MyFirstSFMLGame/Program.cs`: constructs the game and starts its loop.
- `MyFirstSFMLGame/Engine/`: scenes, object lifecycle interfaces, resource management and timing.
- `MyFirstSFMLGame/Components/`: component, transform, sprite renderer, collider, rigidbody and audio examples.
- `MyFirstSFMLGame/PhysicsEngine/` and `GameScripts/`: prototype physics management and gameplay examples.

The scene code illustrates object initialization and iteration for updates and drawing. The latest historical commit explicitly records object-instantiation/initialization issues; this is an instructive work-in-progress, not a production-ready reusable engine.

## Reproduce

The project targets .NET 7 and references SFML.Net **2.5.0**. Open `MyFirstSFMLGame.sln` in Visual Studio or attempt:

```sh
dotnet restore MyFirstSFMLGame.sln
dotnet build MyFirstSFMLGame.sln
dotnet run --project MyFirstSFMLGame/MyFirstSFMLGame.csproj
```

A graphical environment and compatible native SFML dependencies are required. These commands were not executed as part of this review.

## Learning & license

The original teaching goals include advanced C# concepts, game loops, input, rendering, sound and collision detection. See the [GNU Affero General Public License v3 text](LICENSE.txt), and consult the SFML documentation and C# programming guide for study. Contributions and issue reports are welcome.
