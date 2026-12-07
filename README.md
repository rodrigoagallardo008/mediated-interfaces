# Mediated Interfaces

A room in Times Square connects visitors on the street with visitors in a headset. The thesis maps the cameras, projections, and data that make that encounter possible.

![Assembly study for the Times Square installation.](images/mediated-assembly.webp)

## Map viewer

From the repository root, serve the [portfolio viewer](web/index.html) with Python 3.

~~~sh
python -m http.server 8000 --bind 127.0.0.1 --directory web
~~~

Open http://127.0.0.1:8000/ and select a layer. The viewer loads the drawing from the public portfolio media host.

[Systems diagram · SVG](drawings/input-processing-output.svg) · [University of Houston thesis](https://hdl.handle.net/10657/14984)

[Portfolio](https://www.rodrigogallardo.com/mediatedinterfaces)

**Author** · Rodrigo A. Gallardo, University of Houston, 2023.
