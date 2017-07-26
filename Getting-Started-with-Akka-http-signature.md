## Running the server

In order to run a local server one must first locally clone the [Read-write-web play repository](https://github.com/read-write-web/rww-play). After that the user must navigate to their local Rww-play directory and run git there. For more information on how to run the server and the exact command used refer to the [Rww-play README page](https://github.com/read-write-web/rww-play).

Users can also publish on their local Read-write-web play. In order to do this, a user must run the following commands inside the local rww-play directory.

```bash
$ git 
> publishLocal
```

One can then import it into their scripts from inside the ammonite shell. The user should then be able to make a get on your local rww-play and see if you can access a resource with access control... That means you'll need to make yourself a key.
