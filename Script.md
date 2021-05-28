### Printf

簡單來說就是 printf 可以使用更多種格式 (ANSI C format) 輸出到標準輸出.可以使用的格式如下.
%c char single character
%d (%i) int signed integer
%e (%E) float or double exponential format
%f float or double signed decimal
%g (%G) float or double use %f or %e as required
%o int unsigned octal value
%p pointer address stored in pointer
%s array of char sequence of characters
%u int unsigned decimal
%x (%X) int unsigned hex value



剛剛有使用到 \n 他們是控制字元的 跳脫序列（Escape Sequences）,可用的格式化輸出說明如下:
\\ – \
\” – ”
\a – alert, ascii 7
\b – backspace, ascii 8
\t – tab, ascii 9
\n – newline, ascii 10
\v – vertical tab, ascii 11
\f – formfeed, ascii 12
\r – carriage return, ascii 13
\ddd – 1, 2 or 3 octal digits for ascii ddd
\xhh – 1 or 2 hex digits for ascii hh



# Perl