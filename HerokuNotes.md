# HerokuNotes

Notizen und Links zu Heroku.

## CLI Usage

[CLI Usage](https://devcenter.heroku.com/articles/using-the-cli)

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

    web: lein with-profile production trampoline run -m demo.web $PORT

Start your application locally using Foreman

    foreman start

Create the app:

    $ heroku create
    Creating glowing-snow-27... done
    Created http://glowing-snow-27.herokuapp.com/ | git@heroku.com:glowing-snow-27.git
    Git remote heroku added

*Deploy your application to Heroku*

$ git push heroku master
Counting objects: 7, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (7/7), 710 bytes, done.
Total 7 (delta 0), reused 0 (delta 0)

Your app will come up on port 5000. Hit it with curl or a web browser, then Ctrl-C to exit.

You can now instruct Heroku to execute a process type. Heroku does this by running the associated command in a dyno. Let’s ensure we have one dyno running the web process type:

    $ heroku ps:scale web=1

You can check the state of the app’s dynos. The heroku ps command lists the running dynos of your application:

    $ heroku ps
    === web: `lein trampoline run -m demo.web`
    web.1: up for 5s

Visit the app in our browser with heroku open.    

    $ heroku open
    Opening glowing-snow-27... done

*Dyno idling and scaling*

Having only a single web dyno running will result in Heroku periodically idling the dyno after a period of inactivity. This causes a delay of a few seconds for the first request after idling. Subsequent requests will perform normally.

To avoid this, you can scale to more than one web dyno. For example:

    $ heroku ps:scale web=2

but this exceeds the number of free dyno-hours per month (750) 

*View the logs*

    $ heroku logs

*Console*

    $ heroku run lein repl

*One-off scripts*

You can run a one-off Clojure script attached to the terminal as long as the script exists in your deployed app. 

*Using a SQL database*

If you do need a SQL database for your app, request one explicitly:

heroku addons:add heroku-postgresql:dev

## Begriffe

*Dyno*

A dyno, the basic unit of composition on Heroku, is a lightweight container running a single user-specified command. You can think of it as a virtualized unix container—it can run any command that makes sense given the default environment in that container (what we supply in the Cedar stack), and in your slug (which will be based on your code and language run times).

*Stack*

A stack is a complete deployment environment including the base operating system, the language runtime and associated libraries. Available Stacks (02/2013) are 1. Celadon Cedar = Ubuntu 10.04, 2. Badious Bamboo = Debian Lenny 5.0

*Slug*

Slugs are compressed and pre-packaged copies of your application optimized for lightning-fast distribution across the dyno manifold.

## Links

[Getting Started with Clojure on Heroku](http://devcenter.heroku.com/articles/clojure#deploy-your-application-to-heroku)

[Building a Database-Backed Clojure Web Application](http://devcenter.heroku.com/articles/clojure-web-application)

[Configuration and Config Vars](http://devcenter.heroku.com/articles/config-vars)

[Choosing the Right Heroku Postgres Plan](https://devcenter.heroku.com/articles/heroku-postgres-plans#starter-tier)