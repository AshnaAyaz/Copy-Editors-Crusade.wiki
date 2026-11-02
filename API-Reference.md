## Summary

Developers can use the OpenStreetMap API to read map data in their own apps. We rewrote the documentation for four read-only endpoints. They do not change the map and do not require a login.

**[Open the full API documentation on SwaggerHub](https://app.swaggerhub.com/apis/copyeditorscrusade/Crusade/1.0.0)**

## Endpoints

| Endpoint | What it does | Benefit |
|---|---|---|
| **GET /capabilities** | Returns the server's limits and status | Avoid failed requests by checking the limits first |
| **GET /map** | Returns all map data inside a small area | Get everything in an area with one request |
| **GET /node/{id}** | Returns one map point | Get one place's location and details quickly |
| **GET /notes** | Returns reported map problems in an area | Show where the map needs fixing |

## Where to start

1. Read **GET /capabilities** first, to learn the limits.
2. Then use **GET /map**, **GET /node/{id}**, or **GET /notes**, depending on what you need.

All four endpoints are documented on one page: **[OpenStreetMap API – Beginner Guide on SwaggerHub](https://app.swaggerhub.com/apis/copyeditorscrusade/Crusade/1.0.0)**

## Related topics

- [[What is OpenStreetMap]]
- [[What Are Map Notes]]
- [[OSM Data Elements: Nodes, Ways and Relations]]