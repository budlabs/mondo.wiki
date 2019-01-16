THEMES
------

Theme files are located in *MONDO_DIR*/themes, to create a new theme, use the `-n` option.  

The first word of each line is the name of a **mondo variable**, the rest of the line (excluding white space between the first and the second word) will be the value of that variable. Below i create a simple theme called `example`. (the theme name is always it's filename.)  

``` shell
$ cat << EOF > ~/.config/mondo/themes/example
# example theme
author    Nils Kvist
blue #0000FF
fontface Terminus
EOF
```

*in the example above the theme file is created directly, it is strongly recommended to use: * `mondo -n THEME` *to create a theme*.  

Lines starting with `#`, will be ignored.
The example above would result in three variables:    

  * author="Nils Kvist"
  * blue="#0000FF"
  * fontface="Terminus"
