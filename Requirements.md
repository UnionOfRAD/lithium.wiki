To run Lithium following requirements must be met:

* PHP >= 5.3
* Disabled Magic Quotes. 
* Disabled Register Globals.

The following are suggestions and no hard requirements or requirements under certain circumstances:

* Short Open Tags should be disabled. Lithium comes with it's own templating also this makes your code more portable.
* Lithium should not used with PHP compiled with curlwrappers. This is an experimental (and broken) feature.
* The `mbstring`, `intl` or `iconv` extension must be available when using the Lithium G11N boostrap.
* Disabled function overloading when using the `mbstring` extension.

Suggested combined `php.ini` configuration:

```
register_globals = Off
magic_quotes_gpc = Off
short_open_tag = Off
mbstring.func_overload = 0
