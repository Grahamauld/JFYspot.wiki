Welcome to the JFYspot wiki!

As of 123solar v 1.8.1 you need to make a few tweaks to use jfyspot as it's not supported out of the box.

Here are the files you need (three protocol files and one modified file) [http://bramley.auld.me.uk/123solar/123solar1.8.1-addjfy.tar.gz](http://bramley.auld.me.uk/123solar/123solar1.8.1-addjfy.tar.gz)

cd to the folder you've got 123solar in and then unpack the archive to do the business.

If you want to do it manually:

pop these three files in 123solar/scripts/protocols/

[jfyspot.php](http://bramley.auld.me.uk/123solar/jfyspot.php)

[jfyspot_checks.php](http://bramley.auld.me.uk/123solar/jfyspot_checks.php)

[jfyspot_startup.php](http://bramley.auld.me.uk/123solar/jfyspot_startup.php)

then patch 123solar/admin/admin_invt.php with the file
[admin_invt.php.diff](http://bramley.auld.me.uk/123solar/admin_invt.php.diff)

or just add jfyspot to the end of $portlist (approx line 72)
