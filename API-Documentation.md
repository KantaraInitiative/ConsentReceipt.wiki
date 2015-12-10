Caitlins-MacBook:~ Caitlin$ mkdir DevRoot
mkdir: DevRoot: File exists
Caitlins-MacBook:~ Caitlin$ cd DevRoot
Caitlins-MacBook:DevRoot Caitlin$ 
Caitlins-MacBook:DevRoot Caitlin$ git clone https://github.com/OpenConsent/ConsentReceipt
Cloning into 'ConsentReceipt'...
remote: Counting objects: 145, done.
remote: Compressing objects: 100% (124/124), done.
remote: Total 145 (delta 27), reused 108 (delta 11), pack-reused 0
Receiving objects: 100% (145/145), 4.26 MiB | 4.16 MiB/s, done.
Resolving deltas: 100% (27/27), done.
Checking connectivity... done.
Caitlins-MacBook:DevRoot Caitlin$ cd ConsentReceipt/mvcr
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ git init
Initialized empty Git repository in /Users/Caitlin/DevRoot/ConsentReceipt/mvcr/.git/
Caitlins-MacBook:mvcr Caitlin$ git add
Nothing specified, nothing added.
Maybe you wanted to say 'git add .'?
Caitlins-MacBook:mvcr Caitlin$ git add .
Caitlins-MacBook:mvcr Caitlin$ git commit -m "committing mvcr repo into git"
[master (root-commit) b07be91] committing mvcr repo into git
 Committer: prhana <Caitlin@CaitlinsMacBook.home>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 39 files changed, 21781 insertions(+)
 create mode 100755 .gitignore
 create mode 100755 LICENSE.txt
 create mode 100755 README.md
 create mode 100755 exampleinput.json
 create mode 100755 jsrsasign.js
 create mode 100755 key.jwk
 create mode 100755 newinput.json
 create mode 100755 package.json
 create mode 100755 public/LICENSE.txt
 create mode 100755 public/README.md
 create mode 100755 public/css/bootstrap-theme.css
 create mode 100755 public/css/bootstrap-theme.css.map
 create mode 100755 public/css/bootstrap-theme.min.css
 create mode 100755 public/css/bootstrap.css
 create mode 100755 public/css/bootstrap.css.map
 create mode 100755 public/css/bootstrap.min.css
 create mode 100755 public/css/main.css
 create mode 100755 public/css/select2-bootstrap.css
 create mode 100755 public/css/select2.css
 create mode 100755 public/css/select2.png
 create mode 100755 public/doc/index.html
 create mode 100755 public/fonts/glyphicons-halflings-regular.eot
 create mode 100755 public/fonts/glyphicons-halflings-regular.svg
 create mode 100755 public/fonts/glyphicons-halflings-regular.ttf
 create mode 100755 public/fonts/glyphicons-halflings-regular.woff
 create mode 100755 public/img/cis.png
 create mode 100755 public/img/kantara.png
 create mode 100755 public/index.html
 create mode 100755 public/js/main.js
 create mode 100755 public/js/vendor/bootstrap.js
 create mode 100755 public/js/vendor/bootstrap.min.js
 create mode 100755 public/js/vendor/jquery-1.11.2.min.js
 create mode 100755 public/js/vendor/jquery.form.js
 create mode 100755 public/js/vendor/jsrsasign.js
 create mode 100755 public/js/vendor/modernizr-2.8.3-respond-1.4.2.min.js
 create mode 100755 public/js/vendor/npm.js
 create mode 100755 public/js/vendor/select2.js
 create mode 100755 public/js/vendor/select2.min.js
 create mode 100755 server.js
Caitlins-MacBook:mvcr Caitlin$ heroku login
Enter your Heroku credentials.
Email: cstilinrooney@gmail.com
Password (typing will be hidden): 
Logged in as cstilinrooney@gmail.com
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ heroku create -r heroku-mvcr
Creating safe-savannah-1706... done, stack is cedar-14
https://safe-savannah-1706.herokuapp.com/ | https://git.heroku.com/safe-savannah-1706.git
Git remote heroku-mvcr added
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ git push heroku-mvcr master
Counting objects: 46, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (42/42), done.
Writing objects: 100% (46/46), 515.36 KiB | 0 bytes/s, done.
Total 46 (delta 3), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Node.js app detected
remote: 
remote: -----> Creating runtime environment
remote:        
remote:        NPM_CONFIG_LOGLEVEL=error
remote:        NPM_CONFIG_PRODUCTION=true
remote:        NODE_ENV=production
remote:        NODE_MODULES_CACHE=true
remote: 
remote: -----> Installing binaries
remote:        engines.node (package.json):  0.10.32
remote:        engines.npm (package.json):   1.4.28
remote:        
remote:        Downloading and installing node 0.10.32...
remote:        npm 1.4.28 already installed with node
remote: 
remote: -----> Restoring cache
remote:        Skipping cache restore (new runtime signature)
remote: 
remote: -----> Building dependencies
remote:        Pruning any extraneous modules
remote:        Installing node modules (package.json)
remote:        body-parser@1.13.3 node_modules/body-parser
remote:        ├── bytes@2.1.0
remote:        ├── content-type@1.0.1
remote:        ├── depd@1.0.1
remote:        ├── on-finished@2.3.0 (ee-first@1.1.1)
remote:        ├── qs@4.0.0
remote:        ├── http-errors@1.3.1 (inherits@2.0.1, statuses@1.2.1)
remote:        ├── debug@2.2.0 (ms@0.7.1)
remote:        ├── type-is@1.6.10 (media-typer@0.3.0, mime-types@2.1.8)
remote:        ├── iconv-lite@0.4.11
remote:        └── raw-body@2.1.5 (unpipe@1.0.0, bytes@2.2.0, iconv-lite@0.4.13)
remote:        
remote:        express@4.12.4 node_modules/express
remote:        ├── merge-descriptors@1.0.0
remote:        ├── utils-merge@1.0.0
remote:        ├── cookie-signature@1.0.6
remote:        ├── methods@1.1.1
remote:        ├── fresh@0.2.4
remote:        ├── cookie@0.1.2
remote:        ├── escape-html@1.0.1
remote:        ├── range-parser@1.0.3
remote:        ├── vary@1.0.1
remote:        ├── finalhandler@0.3.6
remote:        ├── parseurl@1.3.0
remote:        ├── serve-static@1.9.3
remote:        ├── content-disposition@0.5.0
remote:        ├── content-type@1.0.1
remote:        ├── path-to-regexp@0.1.3
remote:        ├── on-finished@2.2.1 (ee-first@1.1.0)
remote:        ├── qs@2.4.2
remote:        ├── depd@1.0.1
remote:        ├── etag@1.6.0 (crc@3.2.1)
remote:        ├── debug@2.2.0 (ms@0.7.1)
remote:        ├── proxy-addr@1.0.9 (forwarded@0.1.0, ipaddr.js@1.0.4)
remote:        ├── send@0.12.3 (destroy@1.0.3, mime@1.3.4, ms@0.7.1)
remote:        ├── accepts@1.2.13 (negotiator@0.5.3, mime-types@2.1.8)
remote:        └── type-is@1.6.10 (media-typer@0.3.0, mime-types@2.1.8)
remote: 
remote: -----> Caching build
remote:        Clearing previous node cache
remote:        Saving 2 cacheDirectories (default):
remote:        - node_modules
remote:        - bower_components (nothing to cache)
remote: 
remote: -----> Build succeeded!
remote:        ├── body-parser@1.13.3
remote:        └── express@4.12.4
remote:        
remote: -----> Discovering process types
remote:        Procfile declares types     -> (none)
remote:        Default types for buildpack -> web
remote: 
remote: -----> Compressing... done, 6.7MB
remote: -----> Launching... done, v3
remote:        https://safe-savannah-1706.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/safe-savannah-1706.git
 * [new branch]      master -> master
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ heroku ps:scale web=1
Scaling dynos... done, now running web at 1:Free.
Caitlins-MacBook:mvcr Caitlin$ 
Caitlins-MacBook:mvcr Caitlin$ 
