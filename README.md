# Mediated Interfaces

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/mediatedinterfaces) · [Grasshopper definition](<grasshopper/MASTER%20MODEL%20BRICK.gh>)

A room in Times Square can be entered from the street or through a headset. People in the installation encounter remote visitors as projected figures. The thesis asks how each person sees the other and what the infrastructure connecting them can record.

The thesis moves from mapping surveillance infrastructure in Manhattan to designing the physical room and its virtual counterpart. The portfolio includes an interactive map and the design drawings. [University of Houston thesis record](https://hdl.handle.net/10657/14984)

## Repeating a brick along a curve

The thesis model uses `Curve Array` to lay out repeated geometry. The path sets the direction of the array, and a number slider sets its count. One array's output becomes the geometry for another array.

| Component output | Connected input |
| --- | --- |
| `Geometry` | `Curve Array · Geometry` |
| `Curve` | `Curve Array · Curve` |
| `Number Slider` | `Curve Array · Count` |
| `Curve Array · Geometry` | `Curve Array · Geometry` |

Open the definition in Grasshopper and supply a brick and guide curve to inspect an array in isolation. The thesis site model provides the architectural context.

**Author** · Rodrigo A. Gallardo, University of Houston, 2023.
