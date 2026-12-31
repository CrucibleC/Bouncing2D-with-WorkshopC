# core/window_sdl: no automated tests

Needs a display, and on the web a browser with WebGL. CI only checks that it compiles, for Windows, Linux and the web.

Check the desktop build by hand:
- the window opens, resizes, and the buttons at the top work;
- Esc and closing the window quit.

Check the web build by hand (the `bouncing2d-web` artifact of a CI run, unzipped and served with `python -m http.server`; it doesn't run from a `file://` address):
- the simulation fills the page, stays sharp, and follows the size of the browser window;
- the buttons react where they are drawn, with a mouse and with touch;
- FPS settles at about the display's refresh rate for a small n;
- Esc does nothing, and browser keys such as F5 still work;
- after switching to another tab and back, the simulation carries on;
- a large n (1000) either runs or keeps the old n, without stopping the page.
