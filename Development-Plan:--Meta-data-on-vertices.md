## Goal

The idea is to add the option to also add meta-data to vertices in a RouterDb. Now this is only possible for edges. Think about including data like:

- Traffic lights or not: can be useful in navigation or even as an active component in routing.
- Meta-data about networks: Think about data on [nodes in a cycle network](http://www.opencyclemap.org/?zoom=18&lat=51.01067&lon=4.36056&layers=B0000).

## Design

We are assuming a very low percentage of vertices will have this kind of data. We need to take this into account when developing a solution. In the implementation with edges, each edge has meta-data, for vertices this is not the case.

We also should seperate 'passive' data from 'active' data, same as is done on the edges, a profile is 'active', meaning it contains stuff like road classification and speeds. The 'passive' data is just meta-data like road names, bridge-tunnel data and so on.

So in short we need to add a sparse map between vertex-id's and another attribute index to map this meta-data to vertices.

## Status

The idea stage, development has not started yet but chances are it will start soon. Some other ideas depend on this feature.
