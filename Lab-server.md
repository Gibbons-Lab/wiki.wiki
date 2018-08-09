## The lab server

Our lab's server is called **moneta** and is a 20 core machine with 500GB of RAM. You will usually connect via ssh from the internal ISB network. For instance:

```bash
ssh user@moneta
```

### Disks and I/O

Moneta does not really have its own disk space which is something that you should keep in mind when running any computation there. Most data is stored on dedicated file servers and accessed over the network so usually all I/O will be limited by network speeds (the ISB network is pretty fast, so it's not that bad).

**So here some tips to deal with that:**

Move large chunks of data when possible.

If your script/program uses temporary files (Qiime does) this will often fill up all available local disk space and crash (since /tmp resides on the small local disk). You can avoid that by explicitly changing the temp directory (just don't forget to clean up afterwards):

```bash
export TMPDIR=./my-tmp
```

Operate from RAM whenever possible. If you program allows you to specify how much memory to use tweak that one to the available RAM.