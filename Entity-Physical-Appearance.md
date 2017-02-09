# Entity Physical Appearance
A cartridge's physical appearance can be described in several ways: SVG representation or basic shape description.
## SVG Representation
(Coming soon...)
## Basic Shape Description
The basic shape description allows the user to describe the basic shapes contained in the physical representation so it can be described using any front end drawing tool. The general syntax for the shapes uses .json format and is described below. The shapes making up the entity are contained in a list of shape objects:
```json
[{"shape object"},{"shape object"},"..."]
```
The following basic shapes are currently supported:
* arc
 * `{ "shape": "arc", "source": {"x": x,"y": y},"mid": {"x": x, "y": y},"sink": {"x": x,"y": y} }`
* line
 * `{"shape": "line","source": {"x": x,"y": y},"sink": {"x": x,"y": y} }`
* circle
 * `{"shape": "circle","location": {"x": x, "y": y}, "radius": radius, "filled": boolean }`
* rectangle
 * `{"shape": "rectangle","width": width, "height": height,"location": {"x": x,"y": y} }`

Where the width, height, and x, y location are values between 0 and 1 indicating a percentage of the whole width or height of a component instantiation of that cartridge.