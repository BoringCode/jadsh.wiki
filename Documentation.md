jadsh is Just Another Dumb SHell. I'm currently developing it as an experiment in building a shell. It isn't production ready, and you probably shouldn't use it. But I'm making it.

## Learning jadsh

When you start jadsh, you should see this:

```
Welcome to jadsh, Just Another Dumb SHell
Type help for instructions on how to use jadsh
you@hostname:~:$ 
```

Shells work by giving them commands. Using jadsh is no different.

A command is executed by typing the name of the command, then a set of arguments to pass to the command.

For example:

```
echo "hello world"
```

This calls the `echo` command and passes the argument `"hello world"`. The result is the text `"hello world"` being output to the screen. All commands in jadsh follow this simple syntax.

Any program on your computer can be executed this way. As long as it exists in the `PATH`, you can call it.

Some examples include:

- ls - list the files and directories in your current working directory
- cd - change the current working directory of jadsh
- echo - output a set of arguments to the shell
- mv - move or rename a set of files