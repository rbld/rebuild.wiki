---

[[_TOC_]]

---

# rbld search
Having rebuild installed and registry location configured one may obtain list of environments published to the registry with `rbld search`:

    [test@rebuild-fedora23-1 ~]$ rbld search

    Searching in 10.0.110.110:5000...

            qemu-fc20:v001
            qemu-fc22:v001


# rbld deploy

Environment from registry is deployed with `rbld deploy`:

    [test@rebuild-fedora23-1 ~]$ rbld deploy qemu-fc20:v001

    Deploying from 10.0.110.110:5000...
    Using default tag: latest

    ...

    Successfully deployed qemu-fc20:v001


# rbld publish

Newly created environment is published at registry with `rbld publish`:

    [test@rebuild-fedora23-1 ~]$ rbld publish qemu-fc22:v001

    Checking for collisions...

    Publishing at 10.0.110.110:5000...

    ...

    Successfully published qemu-fc22:v001


# rbld list

List of deployed and created environments may be obtained with `rbld list`:

    [test@rebuild-fedora23-1 ~]$ rbld list

            qemu-fc20:v001
            qemu-fc22:v001


# rbld rm

Deployed and newly created environments that are not needed anymore can be deleted with `rbld rm`:

    [test@rebuild-fedora23-1 ~]$ rbld rm qemu-fc20:v001