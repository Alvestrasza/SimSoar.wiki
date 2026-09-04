# Tasks and CUP files

## Task planner

Authenticated pilots can create routes from an ordered list of waypoints. Each waypoint has coordinates, an optional name and code, and an observation radius. SimSoar recalculates route distance on the server.

Task visibility follows the same general model as flights:

- public tasks appear in the directory;
- unlisted tasks require their direct link;
- private tasks are restricted to their owner.

## Comparing a flight with a task

Select a visible flight to overlay it on the planned route. A task is complete only when stored track points enter every observation radius in order. Partial results show reached points and the nearest sample for missed points.

## CUP import

The importer accepts header-driven SeeYou CUP waypoint files in UTF-8 or Windows-1252. It can import waypoints into a bounded personal library and create private tasks from the optional related-tasks section. Duplicate files are rejected per user.

## CUP export

Owners can export their tasks. Other visitors can export public tasks. Downloads contain the ordered waypoints, related task, and bounded observation radii in UTF-8.
