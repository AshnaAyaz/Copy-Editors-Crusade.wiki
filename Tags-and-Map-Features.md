## Summary

OpenStreetMap (OSM) uses tags to describe places and objects on the map. These places and objects are called map features. This page explains what tags are, how keys and values work, and how several tags can describe one feature.

## Map features and tags

A map feature represents something in the real world, such as a footpath or a building. OSM uses elements called nodes, ways and relations to
represent these features. Tags describe what the elements represent. For example, a way can show the shape of a path. Its tags tell us what kind of path it is and provide other details.

## Keys and values

Each tag has two parts: a key and a value.

- The key tells us what kind of information the tag provide.
- The value gives the specific information.

Tags are written as `key=value`. The equal sign separates the key from the value. The key comes before the equal sign. The value comes after it.

## Several tags on one feature

One feature can have several tags. Each tag adds a different detail. A path can have tags that describe its type, its surface and whether it has lighting. These tags describe the same feature, but each one gives different information. Together, the tags help us understand more about the feature than its shape alone.

## Further reading

- [Map features](https://wiki.openstreetmap.org/wiki/Map_features)
  lists common tags and links to guidance on tagging.
- [Tags](https://wiki.openstreetmap.org/wiki/Tags)
  explains tags in more detail.

## Example

The screenshot shows a selected footway and its tags. The table on the right lists each tag in two columns:
Key and Value. For this example, focus on the highlighted `footway` row:

| Part | Text | Meaning |
|---|---|---|
| Key | `footway` | The type of footway |
| Value | `sidewalk` | A sidewalk along a road |

Together, the key and value form the tag `footway=sidewalk`. This tag tells us that the selected footway is a sidewalk. The other rows give more details about the same feature.

![The highlighted row shows `footway=sidewalk`](https://github.com/AshnaAyaz/Copy-Editors-Crusade/blob/4cfd9faba1f617ed76cdff3c336939989d9066a6/images/key_value.png)

Figure 1. A selected footway and its tags in the JOSM editor.
The highlighted row shows `footway=sidewalk`.

## Related topics

- [How to Add Tags to a Feature](https://github.com/AshnaAyaz/Copy-Editors-Crusade/wiki/How-to-Add-Tags-to-a-Feature)
- [Common Map Feature Tags](https://github.com/AshnaAyaz/Copy-Editors-Crusade/wiki/Common-Map-Feature-Tags)