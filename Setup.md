There are two options for the users to chose

1.- Use Cacti database

On this setup you want to make sure that the following options is set to true on your config.php

`$use_cacti_db = true;`

2.- Use Syslog external database

To make use of an external database either local or remote, make sure you set the following settings on your config.php

`$use_cacti_db = false;`

}else{
        $syslogdb_type     = $database_type;
        $syslogdb_default  = $database_default;
        $syslogdb_hostname = $database_hostname;
        $syslogdb_username = $database_username;
        $syslogdb_password = $database_password;
        $syslogdb_port     = $database_port;
}