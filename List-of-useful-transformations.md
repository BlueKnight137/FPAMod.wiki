This page contains useful transformations that should make creating animations easier.

# Initial transformation for tools
```json
{
  "rotation": [0, -90, 135],
  "scale": [0.68, 0.68, 0.68]
}
```
This will rotate your tool in a way so that its pointing outwards from the player. It's really useful because rotating the item will be more intuitive this way. Yaw will move it around the apparent y axis, pitch will move it up and down and roll will rotate the item around its own axis.

# Starting location for tools with the previous initial transformation
```json
{
  "translation": [0.630625, -0.32, -0.649375],
  "rotation": [0, 110, 0]
}
```
This will move the item to the place where minecraft would normally put it.