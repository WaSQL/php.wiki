###Installation Instructions for unix systems
1. Download from github and place just below your DocumentRoot directory
1. Change permissions
`chmod 755 *.sh sh/*.sh *.pl`
1. Create Config.xml
`cp sample.config.xml config.xml`
1. Create .htaccess File
`cp sample.htaccess .htaccess`
1. Run dirsetup from document root
`cd html
../wasql_live/dirsetup.sh` 
1. Create an empty database
1. edit config.xml and specify the database to connect to
1. go to the website in a browser. This will setup the meta tables in the database and provide a starting website.
1. browse to /php/admin.php.  Default user/pass is admin/admin

###Installation Instructions for Windows systems
1. install php for windows
1. install apache httpd for windows
1. install mysqsl for windows
1. Download WaSQL from github and place just below your DocumentRoot directory
1. copy sample.Config.xml to config.xml
1. Make the following changes to httpd.conf in the conf folder of apache

    <Directory "C:/Program Files (x86)/Apache Software Foundation/Apache2.2/htdocs">
        Options Indexes FollowSymLinks
        AllowOverride ALL
        RewriteEngine on
        #ignore files
        RewriteCond %{REQUEST_FILENAME} !-f
        #ignore directories
        RewriteCond %{REQUEST_FILENAME} !-d
        #ignore server-status requests
        RewriteCond %{REQUEST_URI} !=/server-status
        #pass everything else to WaSQL
        RewriteRule ^(.*)$ /php/index.php?_view=$1 [L,QSA]
        RewriteRule ^$ /php/index.php?_view=index [L,QSA]
        Order allow,deny
        Allow from all
    </Directory>
    
    <IfModule alias_module>
        Alias /wfiles/ "D:/wasql/wfiles/"
        Alias /php/ "D:/wasql/php/"
        ScriptAlias /cgi-bin/ "C:/Program Files (x86)/Apache Software Foundation/Apache2.2/cgi-bin/"
    </IfModule>

1. restart the apache service by using apachemonitor
1. Create an empty database called {dbname}
1. edit config.xml and specify the database to connect to - {dbname}
1. go to the website (http://localhost) in a browser. This will setup the meta tables in the database and provide a starting website.
1. browse to /php/admin.php.  Default user/pass is admin/admin