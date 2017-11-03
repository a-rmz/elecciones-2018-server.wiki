# Ruby
This server is developed in Ruby, using the Rails framework.

Every OS has different instructions to install [Ruby](https://www.ruby-lang.org/en/documentation/installation/).

After installing Ruby, install also Bundler. [Bundler](https://bundler.io) provides a consistent environment for Ruby projects by tracking and installing the exact gems and versions that are needed.

    $ gem install rails

# Database (RethinkDB)
Install [RethinkDB](https://rethinkdb.com/docs/install/)

### Mac users
> [Download](https://download.rethinkdb.com/osx/rethinkdb-2.3.6.dmg) the disk image, run rethinkdb.pkg, and follow the installation instructions.

Install the RethinkDB python driver to restore the backup

    $ sudo pip install rethinkdb

Open a terminal and keep it running (close when you're not gonna work with the server anymore):

    $ rethinkdb

# Repository
Clone the repository

    $ git clone https://github.com/a-rmz/elecciones-2018-server.git

Change to the directory

    $ cd elecciones-2018-server

Install the dependencies

    $ bin/bundle install

## Tada 🎉 
_Next, [Restore the data!](./Restore-the-data)_