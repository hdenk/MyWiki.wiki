# HerokuNotes

Notizen und Links zu Heroku.

## Clojure Webapp on Heroku

Read and understand the [Clojure getting started](http://devcenter.heroku.com/articles/clojure) article.

Install the [Heroku Toolbelt](http://toolbelt.heroku.com/) on your local workstation. This ensures that you have access to the [Heroku command-line client](http://devcenter.heroku.com/categories/command-line), Foreman, and the Git revision control system.

    $ heroku login
    Enter your Heroku credentials.
    Email: adam@example.com
    Password (typing will be hidden):

Use [Leiningen Template](http://github.com/technomancy/lein-heroku/tree/master/lein-template) for Compojure web apps using Heroku.

    $ lein new heroku myapp
    $ cd myapp
    $ git init
    $ heroku apps:create myapp
    $ git add .
    $ git commit -m "Initial commit"
    $ git push heroku master
    $ curl http://myapp.herokuapp.com

The generated project has a few basics set up beyond the bare Compojure defaults:
* Cookie-backed session store
* Stack traces when in development
* Environment-based config via environ
* HTTP-based REPL debugging via drawbridge

Use a Procfile, a text file in the root directory of your application, to explicitly declare what command should be executed to start a [web dyno](http://devcenter.heroku.com/articles/dynos).