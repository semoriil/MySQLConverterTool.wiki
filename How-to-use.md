# Simple HOWTO for MySQLConverterTool.

I use it like this:  
`php MySQLConverterTool/cli.php -d prject_dir_to_convert -p *.php -u -w -q >> some_log_file`

Saving output is necessary to be able view conversion errors and find them in files later.

Typical problem - usage of mysql_result function. This can't be converted now and should be rewritten. That's bad practice anyway.  
More rare - use of two and more connections at same time but that will be fine if you anywhere used variables to store and use connections.  
Most of warning about mysql_error and mysql_(real_)escape_string can be ignored but if you used them without established connection you have problem.

Hint: before convert process your project with [php-cs-fixer](http://cs.sensiolabs.org/) for PSR-2 or more strict coding standard. In such way you can avoid problems with short tags and so on.