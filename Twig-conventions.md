## Blocks

**preload**: allows to add additional resources to `<head>` like CSS, Javascript, metatags.

**header**: Is the block before the content and contains a logo and a responsive language menu.

**content**: Adds content to the page under the header and before the footer. 

**contentwrapper**: Some templates may use the contentwrapper instead of the content. This may be useful in case a module shares part of its content with all its templates. Using this block gives the possibility to have extra content around the content block. 
An example are the templates in the core module: they are an extension of a base.twig template which in turn extends the main base.twig. 
When a different base.twig is available it is possible to load templates in twig with two syntaxes:
- "@module/path/to/template.twig"
- "module:path/to/template.php" or "module:path/to/template.tpl.php"

**footer**: The standard footer is created to stick at the bottom of the page for short-content pages, but it will be pushed at the end of a long-content page. It contains logo and copyrights. 

**postload**: can be used to include additional scripts. [Note: for best practice avoid writing direct script in the templates, also as a postload, add an external source instead.] 
In the future the idea is to remove preload and postload blocks. All scripts will be bundled together and minified for production. 

## Context variables

**pagetitle**: Used for `<title>`-tag in `<head>`