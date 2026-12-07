# Mediated Interfaces

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/mediatedinterfaces)

A room in Times Square can be entered from the street or through a headset. People in the installation encounter remote visitors as projected figures. The thesis asks how each person sees the other and what the infrastructure connecting them can record.

![Assembly study for the Times Square installation.](images/mediated-assembly.webp)

The thesis moves from mapping surveillance infrastructure in Manhattan to designing the physical room and its virtual counterpart. The portfolio includes an interactive map and the design drawings. [University of Houston thesis record](https://hdl.handle.net/10657/14984)

**Author** · Rodrigo A. Gallardo, University of Houston, 2023.

## Open the thesis map

[The editable systems diagram](drawings/input-processing-output.svg) traces how signals move through the installation. The [interactive map viewer](web/index.html) packages the later portfolio scripts with a standalone HTML entry point. Start a local server from the repository root using Python 3.

~~~sh
python -m http.server 8000 --bind 127.0.0.1 --directory web
~~~

Open http://127.0.0.1:8000/ in a browser. Select a layer in the legend or zoom into the drawing. The map and its overview load from the public portfolio media host, so viewing them requires an internet connection.
