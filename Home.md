Welcome to the JFYspot wiki!

As of 123solar v 1.8.1 you need to make a few tweaks to use jfyspot

Here are the files you need (three protocol files and one modified file) `http://bramley.auld.me.uk/123solar/123solar1.8.1-addjfy.tar.gz`

cd to the folder you've got 123solar in and then unpack the archive to do the business.

If you want to do it manually:

pop these three files in 123solar/scripts/protocols/
`http://bramley.auld.me.uk/123solar/jfyspot.php`
`http://bramley.auld.me.uk/123solar/jfyspot_checks.php`
`http://bramley.auld.me.uk/123solar/jfyspot_startup.php`

then patch 123solar/admin/admin_invt.php with the file
`http://bramley.auld.me.uk/123solar/admin_invt.php.diff`

or just add jfyspot to the end of $portlist (approx line 72)
