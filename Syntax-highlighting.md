# VSCode

Install https://marketplace.visualstudio.com/items?itemName=penrose.penrose-vs

# Vim

* Domain — [sty.vim](https://github.com/penrose/penrose/blob/master/util/vim/syntax/dsl.vim)
* Substance — [sty.vim](https://github.com/penrose/penrose/blob/master/util/vim/syntax/sub.vim)
* Style — [sty.vim](https://github.com/penrose/penrose/blob/master/util/vim/syntax/sty.vim)

To install, put the three files above in `.vim/syntax/`, and add these lines to your `.vimrc`:

```
autocmd BufRead,BufNewFile *.dsl set filetype=dsl
autocmd BufRead,BufNewFile *.sub set filetype=sub
autocmd BufRead,BufNewFile *.sty set filetype=sty
```

# Atom

See [https://github.com/penrose/language-penrose](https://github.com/penrose/language-penrose)