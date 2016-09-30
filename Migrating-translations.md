First read http://ottopress.com/2012/internationalization-youre-probably-doing-it-wrong/. While its examples are from wordpress, the lessons it tries to teach are universal.

## Pre-migration, or how to make the actual migration much less painful

Do this as soon as possible.

### Only use `t()`

SimplesamlPHP has several ways to get a hold of translations, try to find a way to only use `t()`.

### Simplify usage of `t()`

Simplify all usage of `t()` so that the first argument, the `$tag`, is either a simple string, without any concatenation or other fanciness, a variable containing just a string, or a function that returns a simple string. Only one other argument is allowed: the `$replacements` array. If the specific translation is in a template, you're done.

#### `$tag` is a variable

Translation-extractors cannot know what is inside a variable since they only parse but do not run the code. The following is bad:

```
$something->t($myValue);
```

Therefore, before translating the contents of the variable, wrap the contents of the variable with a noop-function when the variable is declared:

```
# declare the variable
$myValue = $something->noop('some string');

# use it
$something->t($myValue);
```
`noop()` is a statically declared method on the Template-class that just returns its argument. You can also call it like so: `SimpleSAML_XHTML_Template::noop()`.

#### `$tag` is concatenated

If you have a a tag that looks like this: 

```
$something->t('{errors:descr_' . $this->data['errorcode'].'}');
```
Then make a mapping from error-code to string to translate somewhere else, and look up the variable: 


```
# Somewhere
$errorCodeStrings = array(
   '404' => noop('{errors:descr_404}'),
   '500' => noop('{errors:descr_500}')
);

# Later in some place that has access to $errorCodeStrings
$something->t($errorCodeStrings[$this->data['errorcode']]);
```
The string is now findable by the parsers that looks for strings to translate.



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

## Major change to translation domains

With the old system, there was lots of translation dictionaries, sometimes several per module. Each dictionary contained all languages. With a gettext-style system, that will be turned on its head: There'll be one file per language per domain, and much fewer domains.

We'll be aiming for a maximum of one translation domain per module, and also much fewer domains in the base system.  We've done some statistics on this, by only loading one language at a time we actually save quite a lot of memory. We also feel that fewer domains will make translations easier: you'll set the domain once per module, and will not have to specify the domain when showing/translating the string.

The old `{module:subdomain:tag}`-style will work for 1.15 but one of the big jobs of 2.0 will be to merge domains, get rid of subdomains, and we hope: switch to human-readable strings and not tags.