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

### Next step 
The next step will be [migrating translations in twig](https://github.com/simplesamlphp/simplesamlphp/wiki/Migrating-translation-in-Twig). 