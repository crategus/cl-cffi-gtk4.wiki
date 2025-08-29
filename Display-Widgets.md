## GtkLabel

The gtk:label [`gtk:label`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_class_label.html) widget displays a small amount of text. As the name implies, most labels are used to label another widget such as a [`gtk:button`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_class_button.html) widget.

### Various Label

![Various Label](https://github.com/crategus/cl-cffi-gtk4/blob/master/doc/figures/gtk-label-various.png)

Labels may contain mnemonics and can be made selectable. Selectable labels allow the user to copy the label contents to the clipboard. To make it easy to format text in a label, changing colors, fonts, and so on, label text can be provided in a simple markup format.  

A label can contain any number of paragraphs, but will have performance problems if it contains more than a small number. Paragraphs are separated by newlines or other paragraph separators understood by Pango.  

GTK supports markup for clickable hyperlinks in addition to regular Pango markup.

This is the complete code for the examples shown in the above figure:
```
(in-package :gtk4-example)

(defparameter *text1* "This is a normal label.")
(defparameter *text2*
              (format nil "This is a multiline label.~%~
                           Second line.~%~
                           Third line."))
(defparameter *text3*
              (format nil
                      "This is a center justified~%~
                       multiline label.~%~
                       Third line."))
(defparameter *text4*
              (format nil
                      "This is a right justified~%~
                       multiline label.~%~
                       Third line."))

(defun make-header (text)
  (make-instance 'gtk:label
                 :xalign 0
                 :margin-top 6
                 :use-markup t
                 :label (format nil "<b>~A</b>" text)))

(defun do-label-various (&optional application)
  (let* ((hbox (make-instance 'gtk:box
                              :orientation :horizontal
                              :margin-bottom 12
                              :margin-top 12
                              :margin-start 12
                              :margin-end 12
                              :spacing 24))
         (window (make-instance 'gtk:window
                                :application application
                                :title "Various Label"
                                :child hbox
                                :default-width 250
                                :border-width 18))
         (vbox1 (make-instance 'gtk:box
                               :orientation :vertical
                               :spacing 6))
         (vbox2 (make-instance 'gtk:box
                               :orientation :vertical
                               :spacing 6)))
    ;; Create Normal Label
    (gtk:box-append vbox1 (make-header "Normal Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label :label *text1*))
    ;; Create Multi-line Label
    (gtk:box-append vbox1 (make-header "Multiline Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label :label *text2*))
    ;; Create Left Justified Label
    (gtk:box-append vbox1 (make-header "Center Justified Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :justify :center
                                         :label *text3*))
    ;; Create Right Justified Label
    (gtk:box-append vbox1 (make-header "Right Justified Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :justify :right
                                         :label *text4*))
    ;; Create mnemonic label
    (gtk:box-append vbox1 (make-header "Mnemonic Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :use-underline t
                                         :label "With _Mnemonic"))
    ;; Create selectable label
    (gtk:box-append vbox1 (make-header "Selectable Label"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :selectable t
                                         :label "This label is selectable"))
    ;; Create label with markup
    (gtk:box-append vbox1 (make-header "Labels with markup"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :use-markup t
                                         :label "<small>Small Text</small>"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :use-markup t
                                         :label "<b>Bold Text</b>"))
    (gtk:box-append vbox1 (make-instance 'gtk:label
                                         :use-markup t
                                         :label
                                         (format nil
                                         "Go to ~
                                         <a href=\"http://gtk.org/\">~
                                         GTK Website</a> ...")))
    ;; Create line wrapped label
    (gtk:box-append vbox2 (make-header "Line Wrapped Label"))
    (gtk:box-append vbox2 (make-instance 'gtk:label
                                         :wrap t
                                         :label *lorem-ipsum-short*))
    ;; Create filled and wrapped label
    (gtk:box-append vbox2 (make-header "Filled and Wrapped Label"))
    (gtk:box-append vbox2 (make-instance 'gtk:label
                                        :wrap t
                                        :justify :fill
                                        :label *lorem-ipsum-short*))
    ;; Put boxes into the window and present the window
    (gtk:box-append hbox vbox1)
    (gtk:box-append hbox (gtk:separator-new :vertical))
    (gtk:box-append hbox vbox2)
    (gtk:window-present window)))
```
Last updated: 2025-08-29

### Label with Pango Attributes and a Pango Tab Array

![Label with Pango Attributes](https://github.com/crategus/cl-cffi-gtk4/blob/master/doc/figures/gtk-label-attributes.png)

This example demonstrates how to use Pango attributes to style the text of a label. The attributes are created with the [`pango:attribute-new`](https://crategus.com/books/cl-cffi-gtk4/pages/pango_fun_attribute-new.html) function, added to a Pango attribute list with the
[`pango:attr-list-insert`](https://crategus.com/books/cl-cffi-gtk4/pages/pango_fun_attr-list-insert.html) function and set on the label with the [`gtk:label-attributes`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_fun_label-attributes.html) function.
  
The second label uses a Pango tab array to format a 3x3 table with aligned entries. The Pango tab array is created with the [`pango:tab-array-new-with-positions`](https://crategus.com/books/cl-cffi-gtk4/pages/pango_fun_tab-array-new-with-positions.html) function and set on the label with the [`gtk:label-tabs`](https://crategus.com/books/cl-cffi-gtk4/pages/gtk_fun_label-tabs.html) function.

```
(in-package :gtk4-example)

(defun do-label-attributes (&optional application)
  (let* ((attrlist (pango:attr-list-new))
         (box (make-instance 'gtk:box
                             :orientation :vertical
                             :spacing 12
                             :margin-top 12
                             :margin-start 24
                             :margin-end 24
                             :margin-bottom 24))
         (window (make-instance 'gtk:window
                                :application application
                                :title "Label with Pango Attributes"
                                :child box
                                :default-width 380
                                :border-width 18)))
    ;; Label with Pango Attributes
    (let ((attrs (list (pango:attribute-new :weight 4 9 :bold)
                       (pango:attribute-new :style 11 15 :italic)
                       (pango:attribute-new :background 15 20 0 65000 0)
                       (pango:attribute-new :foreground 21 31 65000 0 0)))
          (label (make-instance 'gtk:label
                                :label "The label with Pango attributes.")))
      ;; Insert attributes on attibute list
      (dolist (attr attrs)
        (pango:attr-list-insert attrlist attr))
      ;; Set attributes on label
      (setf (gtk:label-attributes label) attrlist)
      ;; Append header label and label with attributes
      (gtk:box-append box (make-instance 'gtk:label
                                         :use-markup t
                                         :label "<b>Pango Attributes</b>"
                                         :xalign 0.0))
      (gtk:box-append box label))
    ;; Label with Pango tab array
    (let* ((tabs (pango:tab-array-new-with-positions 3 t
                                                     :left 0
                                                     :decimal 90
                                                     :right 180))
           (text (format nil
                   "one~c2.0~cthree~%four~c5.555~csix~%seven~c88.88~cnine"
                   #\Tab #\Tab #\Tab #\Tab #\Tab #\Tab))
           (label (make-instance 'gtk:label
                                 :label text)))
      ;; Set character for decimal point
      (setf (pango:tab-array-decimal-point tabs 1) #\.)
      ;; Set Pango tab array on label
      (setf (gtk:label-tabs label) tabs)
      ;; Append header label and label with Pango tab array
      (gtk:box-append box (make-instance 'gtk:label
                                         :use-markup t
                                         :label "<b>Pango Tab Array</b>"
                                         :xalign 0.0))
      (gtk:box-append box label))
    ;; Present window
    (gtk:window-present window)))
```
Last updated: 2025-08-29
