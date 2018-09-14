# Usage Ideas

```vim
"format json blocks jq: https://stedolan.github.io/jq/
call toop#mapShell('jq .', '<leader>jb')

call toop#mapShell("tr '\"' \"'\"", '<leader>tsq')
call toop#mapShell('md5sum | cut -d " " -f1 ', '<leader>md5')
call toop#mapShell('mycopy', '<leader>mc')
call toop#mapShell('run_function trim ', '<leader>tr')
call toop#mapShell('url-decode ', '<leader>d')
call toop#mapShell('run_function toCamelCase', '<leader>tcc')
call toop#mapShell('run_function toSnakeCase', '<leader>tcs')
call toop#mapShell('jq .', '<leader>jq')
call toop#mapShell('jq .', '<leader>jb')
call toop#mapShell('url-to-json', '<leader>ju')
call toop#mapShell('run_function alnum ', '<leader>a')
"unescape
call toop#mapShell('sed "s/\\\//g" ', '<leader>u')
call toop#mapShell('run_function sql_format', '<leader>sb')
call toop#mapShell('run_function xml_beautifier', '<leader>x')
call toop#mapShell('run_function xml_beautifier', '<leader>xb')
call toop#mapShell('base64', '<leader>e64')
call toop#mapShell('base64 --decode ', '<leader>d64')


"translate
call toop#mapShell('translate.sh en pt', 'tep')
call toop#mapShell('translate.sh pt en', 'tpe')
call toop#mapShell('translate.sh pt de', 'tpd')
call toop#mapShell('translate.sh en de', 'ted')
call toop#mapShell('translate.sh de en', 'tde')
call toop#mapShell('translate.sh de pt', 'tdp')
call toop#mapShell('translate.sh en fr', 'tef')
call toop#mapShell('translate.sh en la', 'tel')
call toop#mapShell('translate.sh la en', 'tle')
call toop#mapShell('translate.sh de en', '<leader>ge')
"translate English to German
call toop#mapShell('translate.sh en de', '<leader>eg')

call toop#mapShell('tr " " "\n"', '<leader>sn')
"make numbered list
call toop#mapShell("awk 'BEGIN { c=1 } // { print c\". \"$0; c = c+1 }'", '<leader>nl')
"make list
call toop#mapShell("awk '// { print \"- \"$0 }'", '<leader>ml')
call toop#mapShell('graph-easy', '<leader>mg')
call toop#mapShell('runFunction yml2json', '<leader>yj')
call toop#mapShell('runFunction toggleQuote', '<leader>tq')

fun! FoldSomething(str)
    let comment=split(&commentstring, '%s')
    if len(l:comment)==1
        call add(comment, l:comment[0])
    endif
    return l:comment[0]." {{{\n".a:str."\n".l:comment[1]."}}}"
endfun

call toop#mapFunction('FoldSomething', '<leader>fo')

```



## Markdown blocks

```vim
call toop#mapAround('~~', '~~', '<leader>st')
"math block
call toop#mapAround('$', '$', '<leader>mb')
call toop#mapAround('`', '`', "<leader>`")
call toop#mapAround("'", "'", "<leader>'")
call toop#mapAround('"', '"', '<leader>"')
call toop#mapAround('*', '*', '<leader>*')
call toop#mapAround('(', ')', '<leader>(')
call toop#mapAround('[', ']', '<leader>[')
call toop#mapAround('{', '}', '<leader>{')
call toop#mapAround('$', '$', '<leader>$')
call toop#mapAround('<', '>', '<leader><')
"markdown italic
call toop#mapAround('*', '*', '<leader>it')
"markdown bold
call toop#mapAround('**', '**', '<leader>bo')
call toop#mapAround("***\n", '***', '<leader>hl')
call toop#mapAround("```sh\n", "\n```", '<leader>c')
```




