# Example Config
This is literally my configuration with all the rest of the default
``` Vim
" Dictioinary of Dir Themplates
let g:vimFilesThemplatesDir = {
    \ 'react-native': 'react/native.txt'
    \}
" Dictionary of Files Themplates
let g:vimFilesThemplatesFiles = {
    \ 'bootstrap': 'web/bootstrap.html'
    \}

" Simple Created Relative Directory
noremap <leader>cd :call VimFiles#CreateDir()<Cr>
" Simple Created Relative File
noremap <leader>cf :call VimFiles#CreateFile()<Cr>
" Create Directories based in themplate
noremap <leader>ce :call VimFiles#CreateDirThemplate()<Cr>
" Create File based in themplate
noremap <leader>cr :call VimFiles#CreateFileThemplate()<Cr>
```