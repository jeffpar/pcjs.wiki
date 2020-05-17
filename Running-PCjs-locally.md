PCjs is always ready to run at [pcjs.org](https://www.pcjs.org), thanks to [GitHub](https://github.com/), since we updated the project to use [GitHub Pages](https://pages.github.com).

However, if you want to run PCjs locally, on your own computer, it's still fairly easy.  Here's a summary of the
[basic steps](https://help.github.com/en/github/working-with-github-pages/testing-your-github-pages-site-locally-with-jekyll) to install Jekyll -- the HTML page generator used by GitHub pages -- locally and run your own PCjs web server:

 1. Clone this repository onto your computer
 2. Install Ruby (on OS X, it should already be installed)
 3. Install Bundler (on OS X, run `sudo gem install bundler`)
 4. In the root of this repository, run `bundle install`
 5. Run `bundle exec jekyll serve` to start the web server

Now open a web browser and go to `http://localhost:4000/`.  You're done!

Some useful server options include:

	bundle exec jekyll serve --host=0.0.0.0 --port #

The *--host=0.0.0.0* option makes it possible to access the web server from other devices on your local network;
for example, you may want to run PCjs on your iPhone, iPad, or other wireless device.  And --port allows you
to override the port number (e.g., `--port 80` if you simply want to use `http://localhost/`).

Last but not least, run `bundle update` periodically to keep Jekyll up-to-date.

NOTE: The [old PCjs repository](https://github.com/jeffpar/pcjs) also included a [Node](https://nodejs.org/)-based [web server](https://github.com/jeffpar/pcjs/blob/master/server.js).  That feature (along with that entire repository) is no longer maintained, but it was nice option for Node users, it still works with the older repository, and perhaps someday we'll revisit creating a similar Node-based web server for the current repository.