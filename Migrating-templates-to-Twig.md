Pre-migrate, as soon as possible

## 1. Move use of non-twig functions out of the template and into the page

As a first pass, only functions visible to twig (see http://twig.sensiolabs.org/doc/filters/, http://twig.sensiolabs.org/doc/tags/, and 
http://twig.sensiolabs.org/doc/functions/ for a list) can be called in the template. This includes but is not limited to echoing the contents of `$this->data`, checking the length of something, `if`'s, `foreach`, and translating a string. Any function/method not on `$this` needs to be moved. This of course includes all functions and classes declared in the template itself.

## 2. Things to ignore

Assignments to the following keys in `$this->data`: `'header'`, `'head'`, `'jquery'`, `'autofocus'`.