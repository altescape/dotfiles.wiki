Put this in your `.bashrc`, `.zshrc`, etc.

```
# mkdir and cd into it
function mkd () {
  mkdir -p "$*"
  cd "$*"
}
```

The new improved mkd will let you make a new directory and change into it with support for directory names that contain spaces, and the creation of new directory hierarchies.