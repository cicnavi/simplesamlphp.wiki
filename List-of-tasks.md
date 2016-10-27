This is a list of tasks that need to be done in SimpleSAMLphp, from simple things to more advanced features.

# Easy

- [ ] Switch all PHP files to use spaces instead of tabs ([PSR-2](http://www.php-fig.org/psr/psr-2/) compliance, issue [#458](https://github.com/simplesamlphp/simplesamlphp/issues/458)).

- [ ] Switch all PHP classes to use namespaces.

- [ ] Reformat all PHP files to be [PSR-2](http://www.php-fig.org/psr/psr-2/) compliant (apart from whitespace), paying special attention to our [contribution guidelines](https://github.com/simplesamlphp/simplesamlphp/blob/master/CONTRIBUTE.md#contributing-code).

- [ ] Get rid of all concatenated translation strings.

- [ ] Scrutinize existing modules for problems in their web pages / templates or translation strings, and report the issues found.

- [ ] Find all translations of variables. If the content of the variable is always a string, make sure to surround it with braces, making it explicit what dictionary to use to look for the tag.

# Intermediate

- [ ] Add support for the _REFEDS Research & Scholarship_ and _eduGAIN Code of Conduct_ entity categories to the _[entitycategories](https://github.com/simplesamlphp/simplesamlphp-module-entitycategories/)_ module.

- [ ] Remove logic from templates. Only very basic logic should be done in templates, like `if` clauses or loops. See issues [#454](https://github.com/simplesamlphp/simplesamlphp/issues/454) and [#485](https://github.com/simplesamlphp/simplesamlphp/issues/485) for more information about this.

- [ ] Migrate existing templates to twig to help discover what's missing from the base templates. Add issues accordingly.

- [ ] Document how to migrate templates to twig in the wiki, including a list of solutions for common problems.

- [ ] Clean up the translations in the _consentAdmin_ module. See issue [#465](https://github.com/simplesamlphp/simplesamlphp/issues/465).

- [ ] Add an interface for errors, requiring two methods: `getTitle()` and `getDescription()`. Implementing that interface allows us to have errors that we can inquiry for both title and description, in order to show them.

- [ ] Add classes implementing the new _error interface_, corresponding to every error found in `dictionaries/errors.definition.json`.

# Advanced

- [ ] Create a language installer so that people can add translations of SimpleSAMLphp by installing a module. A [language installer](https://github.com/simplesamlphp/composer-language-installer) is already work in progress but needs to be finished. SimpleSAMLphp needs to be able to look for translations in modules, and incorporate them dynamically into the list of available translations.

- [ ] Add a configuration option that allows skipping the `<samlp:Scoping>` element in SAML authentication responses. See issue [#498](https://github.com/simplesamlphp/simplesamlphp/issues/498).

- [ ] Make it possible for _admin_ authentication sources to run the authentication processing filters defined in `authsources.php`. That way, not only we can use other authentication sources to provide admin login, but also apply filters during the process, like authorization rules. See [this discussion](https://groups.google.com/forum/#!topic/simplesamlphp/9GCBaD2ULjI).

- [ ] Write a tool that extracts strings from twig templates and PHP scripts, and dumps them to a `.po` file. See issue [#493](https://github.com/simplesamlphp/simplesamlphp/issues/493).

- [ ] Add a tool to upload/download strings/translations to/from Transifex. See issue [#493](https://github.com/simplesamlphp/simplesamlphp/issues/493).