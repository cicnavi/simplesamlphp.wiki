# Pre-migrate, as soon as possible

## 1. Move use of non-twig functions out of the template and into the page

As a first pass, only functions visible to twig (see http://twig.sensiolabs.org/doc/filters/, http://twig.sensiolabs.org/doc/tags/, and 
http://twig.sensiolabs.org/doc/functions/ for a list) can be called in the template. This includes but is not limited to echoing the contents of `$this->data`, checking the length of something, `if`'s, `foreach`, and translating a string. Any function/method not on `$this` needs to be moved. This of course includes all functions and classes declared in the template itself.

## 2. Things to ignore

Assignments to the following keys in `$this->data`: `'header'`, `'head'`, `'jquery'`, `'autofocus'`.

## 3. Maintain backwards compatibility

In order for for instance themes that change template-files to still work, the original contents of `$this->data` cannot be changed, only added to. So if you need to change the contents of a value in `$this->data`, leave the original data in place, and add a new key with the new version that you actually use in the template. This also goes when you move a function or class declared in the template to the calling page: put the result in `$this->data` using a new key.

Be generous with comments, sprinkle them everywhere like so:

```
# TODO 2.0: rename 'key2' to 'key' and update template
# TODO 2.0: remove 'key'
```
# Migrating, after 1.15 is out

TBD