This is an overview of features that are either in development or on the roadmap:

## Version 1.0

**- DONE: Configurable profiles: Profiles configurable without rebuilding Itinero or writing your own C# code. Profiles should be embedded in a routerdb.**  
**- DONE: Turn-by-turn instructions: Better default turn-by-turn instructions independent of OSM or shapefile source data.**

## Version 2.0 and beyond

- [PLANNED](https://github.com/itinero/routing/tree/features/constraints): Constrained routing: Routing with constraints like weight limits or vehicle size (width and height).
- [PLANNED] Destination-only access: Handle access constraints where there is destination only access, also when using contracted graphs.


- Support for dynamic weights per edge, for example to handle floating car data.
- Elevation profiles: Output height profiles of calculated routes.
- Elevation-aware routing: Routing that takes into account elevation. Think avoiding steep hills for bicycles.
- No-go areas or maximum speeds based on areas: https://github.com/itinero/routing/issues/19
- Alternative routes.
- Map matching.
- Reevaluate lua for instruction generation of fix performance issues.
- ...