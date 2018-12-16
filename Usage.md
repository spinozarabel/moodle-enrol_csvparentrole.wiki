The only way for this plugin to work is by invoking it using the CLI. 

1. Go to the plugin's CLI directory.

`cd enrol/csvparentrole/cli`

2. Invoke the sync.php command. This command has 2 useful options: -v for verbose and -s for simulation only. So to invoke simulation only and verbose you would type and execute:
`php sync.php -v -s`

To do an actual synchronization with verbose output type and execute:
`php sync.php -v`

If your php executable is not in the path then you will have to specify the full name to the php executable as in:
`/usr/bin/php sync.php -v`

### CRON method


