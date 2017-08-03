## Goal

The idea is to be able to extract a part of a routerdb that can be extracted and can afterwards be used as a standalone routerdb. The part being extracted is decided by a given geographical area, think bounding box or polygon.

## Requirements

- The routerdb needs to be useable without the original one.
- It's NOT the idea to be able to paste routerdb's together afterwards.
- It's NOT the idea to introduce stable vertex id's.

Bottom line, this feature needs to enable extraction of an area, leading to a routerdb identical to the original except limited in geographical area.

## Design

The idea is now to build a new network based on vertices that fall inside a given geographical area, either a boundingbox or polygon. All the rest of the routerdb is copied along. A mapping between the original id's and the new vertex id's needs to be kept to remap turn restrictions, vertex meta-data and so on.

## Status

**PLANNED**
