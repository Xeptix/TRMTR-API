# Changelog

trmtr-api's own versions, newest first. The number is the API's, separate from the mod's; `DEPRECATION.md` says what
each kind of version may change.

## 1.1.0

Additions only: a mod built against 1.0 keeps loading, and one built against 1.1 asks `atLeast(1, 1)` before it calls
anything below on a TRMTR that may be older.

- **`Queries.inspect` and `Inspection`**: what TRMTR knows of a position beyond its record, on a client as on a server.
  The server's "toward next", "recovers in" and "last step", which before reached only TRMTR's own tooltips; the
  reinforcement and ward of any block, worn or not, where `wearAt` is null on unworn ground; the path light kept there;
  and whether a worn square is drawn there, which `wearAt`, answering for the record, cannot tell. On a client the
  server's figures are asked for one position at a time and arrive a moment later (`API.md`, "Inspecting a position").
- **`wearAt` answers a ghost outliving its record**: through the tick between a record leaving a client and its
  square being taken back, the square is still drawn worn there, in every edition, and is answered as it is drawn.
- **`resistanceOf` in a `families/` entry**: the blocks take a family's own resistance setting and follow it as it
  changes, where `resistance` could only copy its number. A file using it says `"requires": "1.1"`, or gives a
  `resistance` beside it for an older TRMTR to read (`FORMAT.md`).
- **An older trmtr-api jar beside TRMTR stops the game**: where its classes would load in place of TRMTR's own, the
  game stops at start on every loader, naming the file to delete, and on Fabric, Fabric Loader refuses it first.
- **Wear patterns of a file's own**: a new kind of data file, `patterns/`, defines a wear look with its own id from a
  few parameters (noise scale, edge softness, spread direction, falloff, roughness and reach) or a mask picture, drawn
  with the worn pixels of a built-in look and falling back to a built-in look where it cannot be drawn. A looks
  entry's new `pattern` key gives a block the pattern beside the `look` an older TRMTR draws, and a pattern's own
  `blocks` give it those blocks as server data, a player's own looks file winning. A server sends every pattern it
  defines to each visitor at join (`FORMAT.md`, "patterns/").
- **Where wear spreads, by the mover**: a new kind, `spreads/`, gives a mover's step, mount and blast their own spread,
  a server's own spread settings changed from their defaults winning over any file (`FORMAT.md`, "spreads/").
- **From 26.1.2, a draw's colors past sixteen take the nearest of the first sixteen**: TRMTR's drawing of a `quad`, where
  each took the sixteenth's (`API.md`, `quad`). Nothing a mod calls changes.
- **256 different wear pictures among a block's states, where 1.0 kept sixteen**: from 1.16.5 a block whose states a
  `looks/` or `families/` file sets apart wears up to 256 different looks and families across them, so a stair given a
  look for each facing and shape keeps all twenty (`FORMAT.md`, "Block selectors").

## 1.0.1

Packaging only: nothing a mod can see changes.

- **On Modrinth, one version for each loader family**: Fabric, Forge and NeoForge, each jar holding the same classes as
  the GitHub Maven's jar and only its own loader's metadata. The jar adds nothing to a game: on Fabric it is a library
  mod that Mod Menu badges as one, and on Forge and NeoForge it is a library the loader keeps apart from TRMT:
  Reimagined's own copy of the API. Players do not need it, as TRMT: Reimagined already includes these classes.
- **`maven.modrinth:trmtr-api:1.0.1`** resolves from this version on, beside `com.trmtgtnh:trmtr-api:1.0.1` on the
  GitHub Maven.

## 1.0.0

The first release.

- **The data format, format 1**: `families/`, `looks/`, `shapes/` and `wearers/` files and `plugin.json`, read from
  mod jars, resource packs, data packs (from 1.16.5) and the config folder (`FORMAT.md`).
- **The Java API, `com.trmtgtnh.api`**: plugins, wear listeners, ground and wearer rules, queries, actions and the
  render hook, the same in every edition and loader (`API.md`).
