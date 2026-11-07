## Summary

Developers can use the OpenStreetMap API to read map data in their own apps. We rewrote the documentation for four read-only endpoints. These endpoints do not change the map and do not need an account or an API key.

**[Open the full API documentation on SwaggerHub](https://app.swaggerhub.com/apis-docs/copyeditorscrusade/Crusade/1.0.0)**

## Endpoints

| Endpoint | What it does | Benefit | Written by |
|---|---|---|---|
| **GET /capabilities** | Returns the server's limits and current status | Avoid failed requests by checking the limits first | Kadria Hussein |
| **GET /map** | Returns all the map data inside a given area: points (nodes), lines and shapes (ways), and groups (relations) | Get all map data inside a given area, with complete shapes, in one request instead of multiple requests | Ashna Ayaz |
| **GET /node/{id}** | Returns one point on the map, with its location and details (tags) | Get one place's details quickly, without downloading a whole area | Anna Ovsiannikova |
| **GET /notes** | Returns the notes inside an area. A note is a short message pinned to a place, for example "This shop has closed." | Show where people reported problems, so they can be found and fixed | Macwilliam Appianing |

## Where to start

1. **GET /capabilities:** check the limits and make sure the API is online.
2. Then choose the endpoint you need:
   - To get **everything in an area**, use **GET /map**.
   - To get **one place** you already know, use **GET /node/{id}**.
   - To get **reported problems** in an area, use **GET /notes**.

## Key terms

| Term | Meaning |
|---|---|
| **Node** | One point on the map, such as a bench or a shop |
| **Way** | A line made of nodes, such as a road, river, or building outline |
| **Relation** | A group of nodes and ways, such as a bus route |
| **Tag** | A label that describes something, such as `amenity=cafe` |
| **Note** | A short message pinned to a place on the map to report a problem |
| **Bounding box (bbox)** | A rectangle on the map, delineated using four numbers that represent the sides of the rectangle in this order: left (west longitude), bottom (south latitude), right (east longitude), top (north longitude) |

## Bounding box

**GET /map** and **GET /notes** both use a bounding box, written as four numbers separated by commas:

| Position | Meaning |
|---|---|
| left | West edge (longitude) |
| bottom | South edge (latitude) |
| right | East edge (longitude) |
| top | North edge (latitude) |

> **Tip:** Tip: To create an OSM bounding box, state longitude before latitude. Map tools generally show latitude first, so check the order when you use coordinates for a bounding box.

| Endpoint | Largest area | Good size |
|---|---|---|
| GET /map | Small (shown by GET /capabilities) | A few streets |
| GET /notes | 25 square degrees | A city or region |

## Example requests

Check the limits and status:

```
https://api.openstreetmap.org/api/0.6/capabilities
```

Get map data for a few streets in downtown Toronto:

```
https://api.openstreetmap.org/api/0.6/map?bbox=-79.3880,43.6420,-79.3850,43.6440
```

Get one map point (node number 123):

```
https://api.openstreetmap.org/api/0.6/node/123
```

Get only the open notes in central London:

```
https://api.openstreetmap.org/api/0.6/notes?bbox=-0.489,51.28,0.236,51.686&closed=0
```

Responses are in **XML** by default. To get **JSON**, add `.json` to the path, for example `/map.json`.

For all parameters, responses, and error codes, see the **[full API documentation on SwaggerHub](https://app.swaggerhub.com/apis-docs/copyeditorscrusade/Crusade/1.0.0)**.

## Related topics

- [[What is OpenStreetMap]]
- [[OSM Data Elements: Nodes, Ways and Relations]]
- [[What Are Map Notes]]