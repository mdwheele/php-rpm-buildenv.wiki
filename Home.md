**php.sh**
```bash
PHP_INI_SCAN_DIR=/afs/eos.ncsu.edu/project/software/php56/etc/php.d; export PHP_INI_SCAN_DIR
PHPRC=/afs/eos.ncsu.edu/project/software/php56/etc; export PHPRC 
export LD_LIBRARY_PATH=/usr/lib64:/afs/eos.ncsu.edu/project/software/php56/usr/lib64

usr/bin/php -dextension_dir=/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules -v
```

Since we don't want to have an alias for `php` to be able to specify runtime configuration as a `-d` option (for `extension_dir`) we must configure where PHP finds its extensions as part of the `php.ini` so any automated build process will need to make this change to `php54`, `php56` etc. configuration. Or perhaps we can specify a relative path there and have it be the same for all distributions of PHP.

**Control**
```
eos$ sh php.sh 
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/dba.so' - libtokyocabinet.so.8: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/imap.so' - libc-client.so.2007: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/interbase.so' - libfbclient.so.2: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/mssql.so' - libsybdb.so.5: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/odbc.so' - libodbc.so.2: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/pspell.so' - libaspell.so.15: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/recode.so' - librecode.so.0: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/sybase_ct.so' - libct.so.4: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/tidy.so' - libtidy-0.99.so.0: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/pdo_dblib.so' - libsybdb.so.5: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/pdo_firebird.so' - libfbclient.so.2: cannot open shared object file: No such file or directory in Unknown on line 0
PHP Warning:  PHP Startup: Unable to load dynamic library '/afs/eos.ncsu.edu/project/software/php56/usr/lib64/php/modules/pdo_odbc.so' - libodbc.so.2: cannot open shared object file: No such file or directory in Unknown on line 0
PHP 5.6.10 (cli) (built: Jul 14 2015 14:46:29) 
Copyright (c) 1997-2015 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2015, by Zend Technologies
```

**With offending extensions removed.. still using shared system libs**
```bash
eos$ sh php.sh 
PHP 5.6.10 (cli) (built: Jul 15 2015 08:00:37) 
Copyright (c) 1997-2015 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2015, by Zend Technologies
```