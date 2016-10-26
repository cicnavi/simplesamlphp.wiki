First get the source, see: https://simplesamlphp.org/docs/stable/simplesamlphp-install-repo

If using apt, you'll also need to install:
* php-curl
* composer
* phpunit

# Test-site with apache

You need the following packages:

* apache2
* libapache2-mod-php

For the virtual host setup see: https://simplesamlphp.org/docs/stable/simplesamlphp-install#section_6

Chcek that the site is enabled with `a2dissite`.

Check that the module is enabled: `php<versionnumber>` should be in the list when running `a2dismod`.

# SSP config

See https://simplesamlphp.org/docs/stable/simplesamlphp-install#section_7

When you start up, make sure that `template.auto_reload` is true. You need to set `template.cache` to the path of a directory writable by apache if you set `template.auto_reload` to false.