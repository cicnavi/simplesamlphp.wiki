# Pre-migrate, as soon as possible

## 1. Move use of non-twig functions out of the template and into the page

As a first pass, only functions visible to twig (see http://twig.sensiolabs.org/doc/filters/, http://twig.sensiolabs.org/doc/tags/, and 
http://twig.sensiolabs.org/doc/functions/ for a list) can be called in the template. This includes but is not limited to echoing the contents of `$this->data`, checking the length of something, `if`'s, `foreach`, and translating a string. Any function/method not on `$this` needs to be moved. This of course includes all functions and classes declared in the template itself.

## 2. Things to ignore

Assignments to the following keys in `$this->data`: `'header'`, `'head'`, `'jquery'`, `'autofocus'`.

## 3. Things to duplicate

* Copy `$this->data['header']` to `$this->data['pagetitle']`. The name "header" is ambiguous and will not be used for the `<title>`-tag and auto-filled `<h1>` in twig.

## 4. Maintain backwards compatibility

In order for for instance themes that change template-files to still work, the original contents of `$this->data` cannot be changed, only added to. So you need to change the contents of a value in `$this->data`. Do this: 

1. leave the original data in place, unchanged
2. add a new key with the new version
3. use they new key in the template, removing the usage of the old key

This also goes when you move a function or class declared in the template to the calling page: put the result in `$this->data` using a new key.

This way, a 3rd party copy of a template will see and use the old values, and your template and newly built things will use the new values.

Be generous with comments, sprinkle them everywhere like so:

```
# TODO 2.0: rename 'key2' to 'key' and update template
# TODO 2.0: remove 'otherkey'
```

# Migrating

Push all twigified stuff to the branch `twigified`, not `master`. Keep the commits atomic and small, as some will be cherry-picked to go on `master` for 1.15. (This goes especially for parent templates and included templates.)

## After 1.15 is out

The `twigified` branch is merged with master.

More TBD