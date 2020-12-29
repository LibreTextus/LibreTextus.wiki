Rapidtextus is a command-line tool for searching in the LibreTextus-database.
To activate Rapidtextus you have to pass the argument `-p` (stands for print instead opening a new session) together with `-s argument` (`-s` stands for search):

```
LibreTextus -p -s argument
```

If not set Rapidtextus uses the default source while searching. If you want to change that use `-S Sourcename` to set the source.

```
LibreTextus -p -S Sourcename -s argument
```

To list all the available sources use `-l`:

```
LibreTextus -l
```

The output will look like this:

```
Textus Receptus NT(Strongs)
Elberfelder 1905
Elberfelder 1905 (2)
Schlachter Bibel 1951 with Strong [ Default ]
Zürcher Bibel 1931
Schlachter 1951
```

The default source will be marked.