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

Create a new template with the same name as the previous PHP template. 
> Note: Do not delete the php template yet!
 
If the page calls a template.php or template.tpl.php, and also a twig template is found with the same name, then the latter will be prioritised. 

All templates should have a pagetitle. This can be set at the beginning of the twig template 
```
{% set pagetitle = 'TITLE_ID'|trans %}
```
Or it can me passed from the php page: 
```
$t->data['pagetitle'] = $this->t('TITLE_ID');
```
The title like most of the strings should be translated. Read more about [translations with twig](https://github.com/simplesamlphp/simplesamlphp/wiki/Migrating-translation-in-Twig).

The next line extends the base.twig. 
```
{% extends 'base.twig' %}
```

Base.twig is the parent template and is composed of different [block tags](https://github.com/simplesamlphp/simplesamlphp/wiki/Twig-conventions). 
Once we know what parent template we need to extend, we open the tag of the block that needs to be filled with content. Usually the block content. 

```
{% block content %}
  ...your code...
{% endblock %}
```
Twig supports setting your own variables, control structures like if clauses and loops. Take a look at the [Twig documentation](https://twig.symfony.com/doc/2.x/templates.html) for template designers if you want to know more. 

Twigified templates are being migrated into the Xnew-ui branch. The parent template base.twig responds to the new user interface, you can find out more about the [new UI](https://github.com/simplesamlphp/simplesamlphp/wiki/New-UI).  
 
