###Installation Instructions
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
