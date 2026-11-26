# CK3RoleplayAutoEvents

A work-in-progress rework of the vanilla event files that resolves many events automatically from
the character's traits, aimed at roleplay runs.

**Game:** Crusader Kings 3 1.16.* · **Mod version:** 0.3 (work in progress) · **Workshop ID:** `3405128965`

## What it changes

55 override files under `events/` holding 451 event definitions, covering activities, artifacts,
councillor tasks, death, decisions, diarchy, several DLCs (bp1, bp2, ce1, ep3, fp2), education and
childhood, interactions, lifestyles, marriage effects, prison, relations, religion, schemes,
secrets, story cycles, stress, trait-specific and yearly events.

Events keep their normal `option` blocks, but 347 of them gain `immediate` logic that decides the
outcome from traits and flags. For example, in `marriage_effect.0011` an `honorable` character
removes the bastard secret, clears the pregnancy flags and takes `medium_stress_loss`; otherwise
the lighter `low_stress_loss` branch applies.

## Notes

- **Work in progress** (`version = "0.3"`). `events/1 BUGGED EVENTS/` holds events that are known
  to misbehave.
- Full-file overrides of vanilla event files: conflicts with any other event mod touching the same
  namespaces.
- Because outcomes are decided in `immediate`, some events no longer offer the player a choice.
  That is the intent, but worth knowing before subscribing.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Crusader Kings III\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
