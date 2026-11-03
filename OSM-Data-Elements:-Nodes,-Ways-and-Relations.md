## Summary

OpenStreetMap (OSM) represents mapped features using three kinds of building blocks, called **elements**: nodes, ways and relations. This page explains what each element is and how they work together to represent real places.

## Detailed Overview

<img width="900" alt="Diagram of the OpenStreetMap data elements: a node as a single point (a bench), a way as connected nodes in a line (a road), a closed way as a loop of nodes around a shaded shape (a building), and a relation as a dashed box grouping a route line and its stops (a bus route)" src="https://github.com/user-attachments/assets/ea98e845-e098-4be9-bc70-19bee775ddae" />

*Figure 1. The three OpenStreetMap element types, with open and closed ways shown separately.*

### Nodes

A **node** is a single point on the map, with an exact location (its latitude and longitude). Mappers use nodes for small features that fit in one spot, such as a bench, a tree or a post box.

Nodes are also the building blocks of ways: every way is made of nodes.

### Ways

A **way** is an ordered sequence of nodes. Ways have two common forms:

- An **open way** starts in one place and ends in another. Most roads, streams and railway lines are open ways.
- A **closed way** forms a loop: its first and last node are the same. Closed ways usually outline **areas**, such as a building or a park.

Not every closed way is an area. A roundabout, for example, is a loop, but it is a road, not an area. Its tags show what it represents.

### Relations

A **relation** is a group of elements that belong together. It can contain nodes, ways, and even other relations.

Mappers use relations to show how different elements belong together. For example, a bus-route relation can group the roads and stops that make up a route. The elements in a relation do not need to touch each other.

### The elements at a glance

| Element | What it is | Typical use | Example |
|---|---|---|---|
| **Node** | One point | Small features | A bench |
| **Way (open)** | Nodes joined in a line | Linear features | A road |
| **Way (closed)** | A line that forms a loop | Areas and loops | A building outline |
| **Relation** | A group of elements | Features made of several parts | A bus route |

### Elements and tags

Nodes and ways define locations and shapes, while relations group related elements. **Tags** describe what elements represent, and all three element types can have tags. To learn more, see [[Tags and Map Features]].

## Example

**One street corner can include all three element types, with both kinds of way.**

Imagine a bus stop on the corner of a street in your town:

| On the street corner | Element | Why |
|---|---|---|
| The bench at the bus stop | Node | It fits in one spot. |
| The street | Open way | It starts in one place and ends in another. |
| The building on the corner | Closed way | Its outline forms a loop around an area. |
| The bus line that stops there | Relation | It groups the streets the bus travels along and the stops where it picks up passengers. |

## Related topics

- [[Tags and Map Features]]
- [[How to Add a Missing Place]]
- [[How to Draw a Building]]
- [[How to Edit an Existing Place]]
- [[OSM Glossary for Beginners]]