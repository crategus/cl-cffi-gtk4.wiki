### 2024-05-05
The cl-cffi-gtk4 library comes with a GTK Demo. The GTK Demo is a collection of examples to demonstrate GTK widgets and features. It is an example in itself.

![GTK 4 Lisp Demo](https://github.com/crategus/cl-cffi-gtk4/blob/master/doc/figures/gtk4-demo.png)

Load the GTK 4 Demo from the Lisp prompt and start it:

    * (asdf:load-system :gtk4-demo)
    T
    * (gtk4-demo:gtk4-demo)

You can select examples in the sidebar or search for them by typing a search term. Double-clicking or hitting the "Run" button will run the demo. The source code and other resources used in the demo are shown in this area.

You can also use the GTK Inspector, available from the menu on the top right, to poke at the running demos, and see how they are put together.

GTK Demo has some command line options:

    * (gtk4-demo:gtk4-demo "-h")
    Anwendungsoptionen:
      -v, --version              Show program version
      -r, --run=EXAMPLE          Run Example
      -l, --list                 List examples
      -a, --autoquit             Quit after a delay

Get a list of all examples from the Lisp prompt with:

    * (gtk4-demo:gtk4-demo "-l")

    GTK 4 Lisp Demo

    Theming in GTK
      DO-CSS-ACCORDION
      DO-CSS-BASICS
      DO-CSS-BLENDMODES
      DO-CSS-MULTIPLEBGS
      DO-CSS-PIXBUFS
      DO-CSS-SHADOWS

    Windows
      DO-WINDOW-SIMPLE
      CREATE-MESSAGE-DIALOG-SIMPLE
      ...

You can run a single example from the Lisp prompt with the "-r" option:

    * (gtk4-demo:gtk4-demo "-r" "do-css-accordion")


***
