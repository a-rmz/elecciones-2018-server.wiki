## Pre-requisite
Make sure you went through the [set up](./Setting-everything-up).

## Get the data!
Go and [download](https://dl.dropboxusercontent.com/s/5cojr3y04gx2l1k/rethinkdb_dump_2017-10-30T23%3A36%3A34.tar.gz?dl=0) the data.

## Restore
Run

    $ rethinkdb restore rethinkdb_dump_2017-10-30T23:36:34.tar.gz

and wait for everything to run.

## Verify
Go to the [RethinkDB dashboard](http://localhost:8080/#dataexplorer), and run the query

    r.db('elecciones_dev').table("pages")

You should see something like this:

![screenshot from 2017-10-31 00-34-11](https://user-images.githubusercontent.com/15201480/32198969-529dbfee-bdd3-11e7-86fa-745ab98da479.png)

## Tada 🎉 

_Next: [Run the server](./Run_the_server)_

