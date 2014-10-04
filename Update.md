## Update from 0.1.x to 1.0.x

Branch 1.0 brings migrations machinery which allows to update Pinboard easy when it requires database schema transformation. 

Switch to branch 1.0

    $ git fetch
    $ git checkout v1.0

Update vendors

    $ php composer.phar update

Register migration

    $ ./console migrations:version --add 20131013132150

## Update between 1.x versions

Switch to branch 1.x

    $ git fetch
    $ git checkout v1.x

Update vendors

    $ php composer.phar update

Apply changes to database

    $ ./console migrations:migrate

Add to `parameters.yml` the new options from `parameters.yml.dist`.