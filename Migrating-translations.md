# Migrating translations

First read http://ottopress.com/2012/internationalization-youre-probably-doing-it-wrong/

## Pre-migration, or how to make the actual migration much less painful

Do this as soon as possible.

### Simplify usage of `t()`

Simplify all usage of `t()` so that the first argument, the `$tag`, is either a simple string, without any concatenation or other fanciness, a variable containing just s string, or a function that returns a simple string. Only one other argument is allowed: the `$replacements` array. If the specific translation is in a template, you're done.

## Migration to twig

After pre-migrating: 

In the template:

Replace simple strings like `FOO`, now translated with`$this-t('FOO')`, with `{% trans %}FOO{% endtrans %}`.

Replace strings with placeholders like this: `Session size: %SIZE%` becomes `Session size: {{ size }}`. Put the values of the array into the context, either in the page or in the template. `$this->t('Session size: %SIZE%', array('%SIZE%' => $this->data['sessionsize']))`becomes
```
{% trans %}Session size: {{ size }}{% endtrans %}
```

If there are several replacements, try to namespace the array instead of putting the values directly in context, in order to prevent naming conflicts:

```
$this->data['login_stats'] = array('succeded': 43214213, 'failed': 32112};
```

Then in the template:

```
{% trans %}There were {{ login_stats.succeded }} logins and {{ login_stats.failed }} failures.{% endtrans %}
```