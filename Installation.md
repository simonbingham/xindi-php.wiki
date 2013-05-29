# Installation

1. [Download and unzip CodeIgniter.](http://ellislab.com/codeigniter)
2. Copy the 'system' directory to your webroot and rename it 'codeigniter'.
3. [Download and unzip Xindi-PHP to your webroot.](https://github.com/simonbingham/xindi-php/archive/master.zip)
4. Create a MYSQL database called 'xindi-php' and run the 'setup.sql' script against it.
5. Open the 'index.php', 'admin/index.php' and 'public/index.php' files in your editor and add the hostname of your machine to the '$dev_host_names' list in each of the files. This step is a little cumbersome so I'll look at improving it in the future.
6. Open the 'admin/config/development/database.php' and 'public/config/development/database.php' files in your editor and enter the connection settings for your database.
7. Ensure the cache directory is writable.
8. That's it!

You can now access the public site at [http://localhost/xindi-php/](http://localhost/xindi-php/) and admin at [http://localhost/xindi-php/admin](http://localhost/xindi-php/admin). The default login details for the admin are 'admin@getxindi.com' and 'password'.