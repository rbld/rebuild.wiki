### Rebuild client configuration
----

Rebuild client configuration is stored in `rebuild.conf` (located in `$HOME/.rbld/rebuild.conf` after installation).

#### Configuring remote

---

In order to use rebuild `deploy` and `publish` features environment registry location need to be set in the rebuild configuration file. To do this add the following lines to `rebuild.conf`:

    REMOTE_NAME=origin
    REMOTE_origin="<REGISTRY IP>:<REGISTRY PORT>"

#### Examples

---

    user@localhost:~$ cat $HOME/.rbld/rebuild.conf
    REMOTE_NAME=origin
    REMOTE_origin="10.0.110.110:5000"