1. Log into your server using the FTP details provided by your host.

2. Copy all the files from the stacey folder into the web directory on your server.
Your web directory should now look like this.

3. Go into the `/app` folder and change the permissions on the `_cache` folder to be `777` (completely public).

4. Visit your website and you should see stacey running with all its default content:

5. Optionally, at this point you can also enable clean urls by renaming your htaccess file to `.htaccess`

If things aren’t displaying correctly, you can visit the [stacey support forums](http://getsatisfaction.com/stacey) for help. If everything looks like the screenshot above, then you probably want to read about creating pages next.