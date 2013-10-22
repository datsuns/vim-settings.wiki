* statusline
```vim
set statusline=%m%F\ \ [%{&encoding}][%{&fileformat}]%y\ \ %l/%L\<%c>\ \ %P
```

* vimfiler
```vim
let g:vimfiler_as_default_explorer = 1
let g:unite_kind_openable_lcd_command = 'lcd'
autocmd FileType vimfiler nmap <buffer> <C-l> :tabnext<CR>
autocmd FileType vimfiler nmap <buffer> <F5>  <Plug>(vimfiler_redraw_screen)
```

* clever-f
```vim
NeoBundle 'rhysd/clever-f.vim'
```
```vim
let g:clever_f_ignore_case = 1
let g:clever_f_use_migemo = 1
```

* white space tailing
```vimd
autocmd FileType c,cpp,java,php autocmd BufWritePre <buffer> :%s/\s\+$//e
```

