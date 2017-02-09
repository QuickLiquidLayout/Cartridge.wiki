# File Format
The cartridge files completely describe an entity that can be used to design continuous flow-based microfluidic devices. The file **must** contain the following elements:
- "CartridgeName"
- "flowPorts"

Additionally the following optional elements are supported:
- "size"
- "controlPorts"
- "functions"
- "component"
## Example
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