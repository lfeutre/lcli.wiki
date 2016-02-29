# Argument Parsing

Probably use [getopt](https://github.com/oubiwann/getopt-erl)

# Subcommands

Possibly something like this:

* top-level (where the "command" is the script)
  - has its own spec
  - parse any args/opts
* parse command
  - has *its* own spec
  - parse the relevant args/opts
* perform this iteratively until there are no much subcommands.

# Sources of Inspiration

## What Erlang Provides

There's really only one function from the Erlang standard library which is useful for getting script args when running a script with an LFE shebang:
* ``(init:get_plain_arguments)`` - See http://erlang.org/doc/man/init.html#get_plain_arguments-0

## Erlang Community Efforts

* [getopt](https://github.com/jcomellas/getopt)

## Clojure's ``cli``

Project page: https://github.com/clojure/tools.cli

This is a pretty close match for the Erlang ``getopt`` community project.

## Python's ``click``

Project page: http://click.pocoo.org/5/

This Python library goes above and beyond ``getopt``: it allows developers to create arbitrarily nested commands (subcommands) each with their own dedicated usages. This is an excellent tool for developing command line applications.
