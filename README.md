# In The Sane

A retro horror game made in 42 hours for the Semester Game Jam 2025. Escape a strange mansion full
of cruel creatures while a sanity bar changes how you should read what you see.

**3rd Place Overall · Best Custom Sound** · Team of 12 · Unity 6, C#, pixel art

**[▶ Play it in the browser on itch.io](https://saderako.itch.io/the-insane)**

![Pixel-art key art of the frightened protagonist, split between calm and panic](docs/key-art.png)

## Gameplay

Explore, find hidden switches and keys, and avoid the creatures that patrol the halls and hunt you
on sight. Your sanity keeps slipping; calm down next to the loyal dog before it runs out. The goal is
to find the one correct path out of the house.

The team made all of the pixel art and every sound, including healing, death, ghost events and the
sanity transitions.

**Controls:** WASD to move, F to interact, E to calm down.

![The protagonist exploring a room of the mansion](docs/screenshot.png)

## My part

I built the sanity system and the creature AI (patrols, chasing, line of sight, camouflage):

- [`SanityController.cs`](trash-horror/Assets/Scripts/SanityControl/SanityController.cs): the sanity system
- [`AIAgents/`](trash-horror/Assets/Scripts/AIAgents): `Hostile`, `Hunter`, `Ghost`, `Friendly` and the other creatures

## Running it

Open the `trash-horror/` folder in Unity Hub (Unity 6000.2). A web build is included in
`trash-horror/The inSane Web Build/`.

## Credits

Made by a team of 12 at the Semester Game Jam 2025. Fork of the team repo
[Kauzoo/sgj-2025-trashhorror](https://github.com/Kauzoo/sgj-2025-trashhorror).
