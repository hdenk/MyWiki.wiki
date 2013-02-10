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

## Begriffe

*Dynos*

A dyno, the basic unit of composition on Heroku, is a lightweight container running a single user-specified command. You can think of it as a virtualized unix container—it can run any command that makes sense given the default environment in that container (what we supply in the Cedar stack), and in your slug (which will be based on your code and language run times).

*Stack*

A stack is a complete deployment environment including the base operating system, the language runtime and associated libraries. Available Stacks (02/2013) are 1. Celadon Cedar = Ubuntu 10.04, 2. Badious Bamboo = Debian Lenny 5.0

*Slug*

Slugs are compressed and pre-packaged copies of your application optimized for lightning-fast distribution across the dyno manifold.