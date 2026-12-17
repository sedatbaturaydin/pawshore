<img src="images/logo.png" alt="Pawshore" width="480">

A cozy 3D island game about a shipwrecked cat who helps rebuild a storm-hit village.
I make it in Godot. A free Windows demo is out, and the full game is in development
for Steam.

**[Download the demo on itch.io](https://sedatbaturaydin.itch.io/pawshore)**

![A purple cat on a wooden pier after catching a sea bream](images/fishing.png)

| | |
|---|---|
| ![Placing a lantern in the village square](images/decorating.png) | ![Fish tanks inside the museum](images/museum.png) |
| Decorating the island | The museum |

![Fishing in the forest pond](images/pond.png)

## The demo

- Fish from the pier, the river and the forest pond
- Catch bugs and donate finds to the museum
- Repair the village and decorate the island
- Play with keyboard and mouse or a gamepad, in 13 languages

## How it is built

**Godot 4.7 · GDScript · Blender · Python · GUT · GodotSteam**

- **Co-op (full game):** up to four players. The host owns the island state, and each
  player keeps their own progress. The networking code uses one transport interface, with
  ENet and Steam implementations behind it.
- **Saves:** player and island state are separate, so visiting a friend's island never
  writes to your own.
- **Content as data:** each island's layout lives in resource files instead of code.
- **Asset pipeline:** Python scripts in Blender generate and prepare many of the models.
- **Tests:** more than 8,800 automated tests, run in parallel shards.

I use AI coding assistants during development. Third-party assets are credited in the
project.

## Source code

The game is a commercial project and includes licensed assets, so its source is private.
This repository is a showcase. I can walk through the code in an interview.
