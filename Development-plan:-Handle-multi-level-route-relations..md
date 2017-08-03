## Goal

The goal is to support advanced routing relations that have multiple levels, this means ways are not directly part of a relation but there may be some 'levels' in between to improve maintainability in OSM.

The goal is to implement this by changing the lua profiles as little as possible, preferrable not at all. The tags of parent relations should just be added to the children as done in the current version.

## Design

There are basically 3 options: 

### Process relations in multiple passes

This will be either very slow because it requires multiple passes over the same file. Another options is to wait for a new feature in OsmSharp that allows the source stream to reposition to a given position.

There are also some breaking changes required in the source stream to allow multiple passes (>2).

### Keep all relations in memory

This is the simplest approach but this scales very badly and probably won't be useable on the planet file.

### Process relations in 2 passes.

This will only support 2-level hierarchy but won't required any breaking changes to the existing preprocessing code. All code can be written inside of an ITwoPassProcessor object.

## Plan

For now use the _process relations in 2 passes_ option and add the first option to the [roadmap for Itinero v2.0](https://github.com/itinero/routing/wiki/Roadmap#version-20-and-beyond).

The main todo's are:

- Detect the 1st level relations in pass 1.
- Process the 2nd level and 1st level relations in pass 2.
  - Don't overwrite tag values by using the OSM comma-seperation scheme.

## Status

**DONE**