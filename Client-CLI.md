### Rebuild client command line interface
----

Main rebuild client application is `rbld`. Run `rbld help` to get usage statement and list of supported commands. Run `rbld help COMMAND` to get usage statement for specific command.

#### Example
----
    user@localhost:~$ rbld help
    Usage:
      rbld help                Show this help screen
      rbld help COMMAND        Show help for COMMAND
      rbld COMMAND [PARAMS]    Run COMMAND with PARAMS

    rebuild: Zero-dependency, reproducible build environments

    Commands:

      checkout
      commit
      create
      deploy
      list
      modify
      publish
      rm
      run
      search
      status
      version
----
    user@localhost:~$ rbld help create

    Usage: rbld create [OPTIONS] ENVIRONMENT

    Create a new environment

      -b NAME, --base NAME    Base docker image, local or from The Docker Hub
      -h, --help              Print usage
