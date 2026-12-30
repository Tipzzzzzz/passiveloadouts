# Passive Loadouts

Each character has three named loadouts. Tree 1 starts with your current build. Trees 2 and 3 start with empty
equipment slots and no allocated nodes. Switching is free. You still pay the normal costs when you refund nodes
on the active tree. A switch never awards passive or refund points. Restoring an allocated tree consumes an unused
one-time free reset, as allocating a passive would.

## Commands

| Command | Effect |
|---|---|
| `/tree` or `/tree list` | Show the active loadout and passive, jewel and gear counts for all three. |
| `/tree <number or name>` | Switch by number (1–3) or case-insensitive name. |
| `/tree rename <new name>` | Rename the active loadout. |
| `/tree rename <number or name> <new name>` | Rename a specific loadout, for example `/tree rename 2 Bossing`. |

Names must be unique and contain at least one letter. Use up to 32 letters, digits, spaces, hyphens or underscores.
The first word cannot be `list` or `rename`. Use the slot number to disambiguate a name that starts with another
loadout's name.

## Optional LECE client

The passive tree header and inventory show three buttons. Brackets mark the active loadout. Click another button
to switch. To rename a loadout, click the active button in the passive tree header, then press Enter or click Save.
The commands work without LECE. There are no settings.

## What switches

- Ordinary passives, mastery effects, passive tree jewels and supported cluster allocations.
- Equipped items, including both weapon sets, flasks and socketed gems. Each loadout keeps its own items.
- Skill bar bindings and slot options for both weapon sets.
- The main ascendancy class and its nodes. A slot saved before your first ascendancy uses your current class.
  Switching between different classes reloads the current area in place. Labyrinth awards stay on the character.
- Second ascendancy nodes. If their Wildwood or Bloodline choice has changed, switch back to that choice first.

Level, point awards, refund points, tattoos, Wildwood charms and the second ascendancy choice stay on the character.
Remove charms first if their sockets would become unavailable. A loadout must fit the current point budgets,
class and socket graph. Unsupported cluster layouts and disconnected allocations block switching.

Switch while alive with an empty cursor and no open trade or vendor offers. Remove unidentified, reserved, stolen, locked or
transformed items first. If a switch is refused, your active build stays in place.

## Saves

Back up `data/mods/passiveloadouts/` together with your character database. Each character ID has a separate
folder scoped to its account and league. Names never become paths. The two alternating files contain the inactive
loadouts and all three names. The character save holds the committed slot and checksum under `passiveloadouts`.
A missing, corrupt or incompatible save blocks changes. Restore a matching backup instead of swapping files
manually. Earlier development builds that kept the entire loadout in the character save are unsupported.

Disabling the mod leaves the active build equipped. Switch back and move items out of inactive loadouts before
removing the mod if you need those items without it.

## Compatibility

Targets LocalExile `0.8.0-beta`, `0.9.0-beta`, `0.9.1-beta` and `0.10.0-beta`. The server uses APIs added after `0.7.3-beta`.

## Install

Use Waypoint's **Browse** panel, or extract `passiveloadouts-<version>.zip` from the
[releases](https://github.com/Tipzzzzzz/passiveloadouts/releases) into `Mods/Binaries/passiveloadouts/` of your LocalExile.

## Build

Needs the .NET 10 SDK and a [LocalExile](https://github.com/LocalExile/LocalExile) checkout, by default `LocalExile/`
beside this repository (pass `-p:LocalExileRoot=<path>` for another). The client half also needs
`LocalExile.Client.Sdk.1.6.0.nupkg` from the
[LECE releases](https://github.com/LocalExile/LocalExile-ClientExtender/releases/tag/1.6.0), in a folder of your choice.

```sh
dotnet build Server/PassiveLoadouts.csproj -c Release -p:ModReleaseOutput=<output folder>/
dotnet build Client/PassiveLoadouts.Client.csproj -c Release -p:ClientSdkFeed=<nupkg folder> -p:ModClientOutput=<output folder>/
```

Without `ModReleaseOutput`, the server half builds straight into the checkout's `Mods/Binaries/passiveloadouts/`.
The release ZIP holds `mod.json`, `passiveloadouts.dll` and `passiveloadouts.Client.dll` at its root.

## License

[Apache License 2.0](LICENSE). Moved here from
[LocalExile-Mods](https://github.com/LocalExile/LocalExile-Mods), where it was released up to version 1.1.5, with fixes from its maintainers.
