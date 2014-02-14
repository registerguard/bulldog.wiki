Raw, quick and dirty instructions (to be cleaned up later):

1. Working with the "master" branch, use Grunt to develop/build the site locally. Use the `dev` builds to test the un-minified and un-uglified versions of the CSS/JS.

1. Once you're ready to go live, run `$ grunt prod`.

1. Commit changes to the to the `bulldog` repo.

1. Merge the "master" branch into the "gh-pages" branch and commit.

1. `$ ssh newsoper@master.registerguard.com` and `$ cd /static/v5/bulldog/`; note that "master.registerguard.com" is a spoofed domain that points to `54.245.231.184` – this is because `static.registerguard.com` is a server cluster and we're running with one "master" and one "slave". By spoofing the IP we can connect directly to the "master". The only drawback is that your updates take 1 minute (at any given time) to update the slave, so be prepared for up to 1 minute of not seeing your changes on the live site.

1. Run `$ git remote update && git status`.

1. `$ git pull` to update the site.

1. Check your prod version (use Firebug to check for JS errors) by visiting `http://XAMPP-SPOOFED-VHOST/registerguard/bulldog/dist/` in your browser. Note that the assets are linked to `static.registerguard.com`, so, until you `pull` to that server, there will be many broken links as the files need to live on the production server before you can test.

	* You can also test the "gh-pages" version of the `dev` build; find links via QR codes in the root `README.md` of this repo.

1. Navigate to https://github.com/registerguard/bulldog/wiki/Home and edit the page; copy the last block of active "build" text and paste it on top – modify the info as you go to update each template on the live servers (as listed in the bullet points of the block you just copied).

1. Open up the RG main site in a browser for a visual.

1. Open up Dreamweaver and open the file: `config01.csp` in the assets folder.

1. Update this line: `set config("build") = "/v5/bulldog/dist/1.0.0/20140214/1"` (change the date) and save.

1. Refresh browser of RG site to make sure nothing's broke.

1. In FTP, go to `projects.registerguard.com` and open `dox/templates/base_bulldog.html`.

1. At the very top of the template, update this line: `{% with build="/v5/bulldog/dist/1.0.0/20140214/1" %}` and save. Test your change by visiting something like an AP page: http://projects.registerguard.com/apf/dc/us-gay-marriage-courts/

1. Lastly, the blogs. Via FTP, go to `blogs.registerguard.com` and open `/rgblog/html/wp-content/themes/octavo/functions.php`.

1. Update the `octavo_build` function; change the date: `return '/v5/bulldog/dist/1.0.0/20140214/1';`. Save.

1. Make sure your changes didn't break anything by visiting the blogs: http://blogs.registerguard.com/

1. Finish updating the "active build versions" page.

Done!