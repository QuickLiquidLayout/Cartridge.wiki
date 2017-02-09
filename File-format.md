# File Format
The cartridge files completely describe an entity that can be used to design continuous flow-based microfluidic devices. The file **must** contain the following elements:
- "CartridgeName"
- "flowPorts"

Additionally the following optional elements are supported:
- "size": Default width and height of the entity
- "controlPorts"
- "functions"
- "component": The physical appearance of the cartridge (entity). See [Entity Physical Appearance](https://github.com/QuickLiquidLayout/Cartridge/wiki/Entity-Physical-Appearance) page

## Format
```json
    {
    "CartridgeName": "<displayed_name>",
    "size": {"width": 0,"height": 0},
    "flowPorts": {"number": 0,"locations": [{"x": 0,"y": 0},{}]},
    "controlPorts": {"number": 0,"locations": [{"x": 0,"y": 0},{}]},
    "functions": [{"name": "<function_name>","parameters": [{"name": "Amount","type": "Decimal"}] }],
    "component": "<Physical Appearance>"
    }
```

## Example
```json
{
"CartridgeName": "SnakeChannel",
"size": {"width": 60,"height": 60},
"flowPorts": {"number": 2,"locations": [{"x": 0.5,"y": 0},{"x": 0.5,"y": 1}]},
"controlPorts": {"number": 0,"locations": []},
"functions": [{"name": "Input","parameters": [{"name": "Amount","type": "Decimal"}] }],
"component": [{"shape": "line","source": {"x": 0.5,"y": 0}, "sink": {"X": 0.5,"y": 0.18}},
              {"shape": "line","source": {"x": 0.5,"y": 0.18},"sink": {"x": 0.85,"y": 0.18}},
              {"shape": "arc","source": {"x": 0.85,"y": 0.18},"mid": {"x": 1, "y": 0.27},"sink": {"x": 0.85,"y": 0.36}},
              {"shape": "line","source": {"x": 0.85,"y": 0.36},"sink": {"x": 0.15,"y": 0.36}},
              {"shape": "arc","source": {"x": 0.15,"y": 0.36},"mid": {"x": 0, "y": 0.45},"sink": {"x": 0.15,"y": 0.54}},
              {"shape": "line","source": {"x": 0.15,"y": 0.54},"sink": {"x": 0.85,"y": 0.54}},
              {"shape": "arc","source": {"x": 0.85,"y": 0.54},"mid": {"x": 1, "y": 0.63},"sink": {"x": 0.85,"y": 0.72}},
              {"shape": "line","source": {"x": 0.85,"y": 0.72},"sink": {"x": 0.15,"y": 0.72}},
              {"shape": "arc","source": {"x": 0.15,"y": 0.72},"mid": {"x": 0, "y": 0.81},"sink": {"x": 0.15,"y": 0.90}},
              {"shape": "line","source": {"x": 0.15,"y": 0.90},"sink": {"x": 0.5,"y": 0.90}},
              {"shape": "line","source": {"x": 0.5,"y": 0.90},"sink": {"x": 0.5,"y": 1}}]
}
```