TBD


# Sources of Inspiration

## What Erlang Provides

There's really only one function from the Erlang standard library which is useful for getting script args when running a script with an LFE shebang:
* ``(init:get_plain_arguments)`` - See http://erlang.org/doc/man/init.html#get_plain_arguments-0

Really, the most useful for our purposes is ``get_plain_arguments`` -- iow, that what needs to be further parsed.

## Erlang Community Efforts

* [getopt](https://github.com/jcomellas/getopt)

## Clojure's ``cli``

Project page: https://github.com/clojure/tools.cli

This is a pretty close match for the Erlang ``getopt`` community project.

## Python's ``click``

Project page: http://click.pocoo.org/5/

This Python library goes above and beyond ``getopt``: it allows developers to create arbitrarily nested commands (subcommands) each with their own dedicated usages. This is an excellent tool for developing command line applications.
