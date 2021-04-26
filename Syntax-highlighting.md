# Official

This is occasionally updated with language changes. Drop us a line if something's broken.

*  VSCode with Typescript and [our extension](https://marketplace.visualstudio.com/items?itemName=penrose.penrose-vs)

# Unofficial

May be out of date with language changes, so use at your own risk. Feel free to fork.

* [installable vim](https://github.com/lsh/penrose-vim) by @lsh
  * [original vim](https://github.com/penrose/penrose/tree/629d5cc469ae3c7ccc2f63c7935c37cc51ff8359/util/vim/syntax) by @GeometryCollective

To install manually, put the three files above in `.vim/syntax/`, and add these lines to your `.vimrc`:

```
autocmd BufRead,BufNewFile *.dsl set filetype=dsl
autocmd BufRead,BufNewFile *.sub set filetype=sub
autocmd BufRead,BufNewFile *.sty set filetype=sty
```

* [emacs](https://github.com/penrose/penrose/tree/629d5cc469ae3c7ccc2f63c7935c37cc51ff8359/util/emacs) by @hypotext
* [Atom](https://github.com/penrose/language-penrose) by @wodeni