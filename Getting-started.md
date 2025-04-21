## Simple Application

We start with a simple application to introduce the Lisp binding to GTK. The `cl-cffi-gtk4` source distribution contains the complete source code for all the examples used in this tutorial. This example can be started from the GTK 4 Lisp Demo. Load and start the the GTK 4 Lisp Demo and search for the "Simple Application" example:

    (load-system :gtk4-demo)
    => T
    (gtk4-demo:gtk4-demo)

The "Simple Application" example is part of the `gtk4-application` package. Alternatively, you can load the `gtk4-application`package and run the example from the Lisp prompt:

    (asdf:load-system :gtk4-application)
    => T
    (gtk4-application:application-simple)


![Simple Application](https://github.com/crategus/cl-cffi-gtk4/blob/master/doc/figures/gtk-application-simple.png)

The program will create an empty 480 x 300 pixel window with the title "Simple Application". The window can be resized and moved. The title bar contains minimize, maximize and close buttons.

This is the complete source code for the example:
```
(in-package :gtk4-application)

(defun application-simple (&rest argv)
  (let (;; Create an application
        (app (make-instance 'gtk:application
                            :flags :default-flags
                            :application-id "com.crategus.application-simple")))
    ;; Connect signal "activate" to the application
    (g:signal-connect app "activate"
        (lambda (application)
          (g:application-hold application)
          ;; Create an application window
          (let ((window (make-instance 'gtk:application-window
                                       :application application
                                       :title "Simple Application"
                                       :default-width 480
                                       :default-height 300)))
            ;; Present the application window
            (gtk:window-present window)
            (g:application-release application))))
  ;; Run the application
  (g:application-run app argv)))
```
[`g:application-flags`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_sym_application-flags.html)

First, a [`gtk:application`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_class_application.html) object is created with `make-instance` and initialized using class properties. The `application-id` property sets the application identifier to `com.crategus.application-simple`. The `flags` property is set to the `:default-flags` value from the
[`g:application-flags`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_sym_application-flags.html) flags. Note that both properties are inherited from the [`g:application`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_class_application.html) parent class.

Next, the `activate` signal for the [`gtk:application`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_class_application.html) object is connected to a Lisp lambda function. The `activate` signal will be emitted when your application is launched with the [`g:application-run`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_fun_application-run.html) function. The [`g:application-run`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_fun_application-run.html) call also takes as arguments the command line arguments `argv`. Your application  can override the command line handling, for example to open files passed on the command line.

Within [`g:application-run`](https://crategus.com/books/cl-cffi-gtk4/pages/gio_fun_application-run.html) the `activate` signal is sent and we proceed into the lambda function connected to the signal. This is were we construct our GTK window, so that a window is shown when the application is launched. The [`gtk:application-window`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_class_application-window.html) widget is created with `make-instance` and initialized using class properties. The `application` property associates the application with the window. The application will be kept alive for at least as long as it has any windows associated with it. The title is set to "Simple application" and the default size to a 480 x 300 pixel window.

Finally, the window is shown with the [`gtk:window-present`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_fun_window-present.html) function.

While the program is running, GTK is receiving events. These are typically input events caused by the user interacting with your program, but also things like messages from the window manager or other applications. GTK processes these and as a result, signals may be emitted on your widgets. Connecting handlers for these signals is how you normally make your program do something in response to user input.
