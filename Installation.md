## Self-hosting

FosterFork is a standard Rails 4 application. You can pretty much follow any of the available install guides, or follow the one below.

#### Clone the code

    git clone git://github.com/FosterFork/FosterFork.git

#### Enter the directory

    cd FosterFork

#### Install required gems

    bundle install

#### Create a settings file

Depending on whether you are setting up the application for a development or a production environment, you need to
create a settings file. The easiest way is to start with the shipped example file.

    cp config/settings.yml.example config/settings/development.local.yml

and/or

    cp config/settings.yml.example config/settings/production.local.yml

Some of the settings parameters are mandatory to set manually, so please refer to the [[Configuration]] page
for all details about available configuration keys. The copy command above is *not* sufficient.

#### Configure the database settings

First, copy the example database config and create the one your instance will be using:

    cp config/database.yml.example config/database.yml

For development environments, the default database configuration uses sqlite, so you don't have to do anything.

For production, however, you will most certainly want to use a Postgres or MySQL database server. Configure those in
`config/database.yml` and refer to the
[Ruby on Rails database configuration documentation](http://guides.rubyonrails.org/configuring.html#configuring-a-database)
for all the details.

#### Create and setup the database tables

    rake db:setup

#### Seeding the database

Run the following command to create an admin user for your installation:

    rake db:seed

If this is omitted, users can as well sign up the usual way, and be made administrators by modifying the SQL tables
through the Rails console. The model to tamper with is called `User`, and the key is `is_admin`.

#### Creating fake data

Especially for development environments, it is often a good idea to have some fake data in the database to play around
with. To do that, run

    rake FosterFork:add_fake_data

Note that you need to have the application configured prior to seeding it with fake data!

#### Precompile assets (only needed for production environments)

    rake assets:precompile

#### Start the server

To start frab in the development environment, simply run

    bundle exec rails server

To start FosterFork in the production environment, make sure you precompiled the assets, then run

    rails server -e production

(Note that for a "real" production environment, you should really use something like unicorn or passenger.)

Navigate to http://localhost:3000/ to use FosterFork.
