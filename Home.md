# BoutTime

There's more to come, but for now the quickest way to start is to grab this source and run things locally in development mode. The following assumes you already have git, node 0.10.x installed.

    $ git clone git@github.com:DerbyBoutTime/bouttime.git
    $ cd bouttime
    $ ./setup.sh

    [... watch as a lot of output flies by ...]

    $ ./node_modules/.bin/gulp
    $ ./bin/bouttime-server

The above will fetch the source, install the necessary dependencies, build the app with the default gulp task, and finally run the app which you can find at http://localhost:3000.