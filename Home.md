  clear
  history
  script <filename.txt>

====KEY STROKES:====
Move: \\
''Ctrl-a'' Move cursor to the beginning of the line. \\
''Ctrl-e'' Move cursor to the end of the line. \\
''Ctrl-f'' Move cursor forward one character; same as the right arrow key. \\
''Ctrl-b'' Move cursor backward one character; same as the left arrow key. \\
''Alt-f'' Move cursor forward one word. \\
''Alt-b'' Move cursor backward one word. \\
''Ctrl-l'' Clear the screen and move the cursor to the top left corner. \\

Delece/Yank: \\
''Ctrl-d'' Delete the character at the cursor location. \\
''Alt-Backspace'' Kill text from the cursor location to the beginning of the current word.
''Alt-d'' Kill text from the cursor location to the end of the current word. \\
''Ctrl-u'' Kill text from the cursor location to the beginning of the line. \\
''Ctrl-k'' Kill text from the cursor location to the end of line. \\
''Ctrl-y'' Yank text from the kill-ring and insert it at the cursor location. \\

Transpose/Convers: \\
''Ctrl-t'' Transpose (exchange) the character at the cursor location with the one preceding it. \\
''Alt-t'' Transpose the word at the cursor location with the one preceding it. \\
''Alt-l'' Convert the characters from the cursor location to the end of the word to lowercase. \\
''Alt-u'' Convert the characters from the cursor location to the end of the word to uppercase. \\

''Alt-?'' Display list of possible completions. On most systems you can also do this by pressing the tab key a second time, which is much easier. \\
''Alt-*'' Insert all possible completions. \\

Search: \\
''ctrl-r'' \\
''ctrl-j'' \\
''ctrl-c'' \\
''Ctrl-p'' Move to the previous history entry. Same action as the up arrow. \\
''Ctrl-n'' Move to the next history entry. Same action as the down arrow. \\
''Alt-<'' Move to the beginning (top) of the history list. \\
''Alt->'' Move to the end (bottom) of the history list, i.e., the current command line. \\
''Ctrl-r'' Reverse incremental search. Searches incrementally from the current command line up the history list. \\
''Alt-p'' Reverse search, non-incremental. With this key, type in the search string and press enter before the search is performed. \\
''Alt-n'' Forward search, non-incremental. \\
''Ctrl-o'' Execute the current item in the history list and advance to the next one. This is handy if you are trying to re-execute a sequence of commands in the history list. \\

History: \\
''!!'' Repeat the last command. It is probably easier to press up arrow and enter. \\
''!<number>'' Repeat history list item number. \\
''!<string>'' Repeat last history list item starting with string. \\
''!?<string>'' Repeat last history list item containing string. \\

====PATHNAME EXPANSION a.k.a. WILDCARDS:====
''*'' any number of any characters character\\
''D*'' \\
''*.txt'' \\
''/usr/*/share*'' \\

''%%[[:%%upper%%:]]*%%'' \\
''%%[!.]%%'' \\
''%%?%%'' exactly one character\\

''%%[^a-c]*%%'' any word not starting with a,b, or c! \\


====ARITHMETIC EXPANSION:====
''%%echo $((2 + 2))%%'' \\
''%%echo $(($((5**2)) * 3))%%'' \\
''%%+%%'' Addition \\
''%%-%%'' Subtraction \\
''%%*%%''' Multiplication \\
''%%/%%'' Division (but remember, since expansion only supports integer arithmetic, results are integers.) \\
''%%%%%'' Modulo, which simply means, “ remainder.” \\
''%%**%%'' Exponentiation \\

====BRACE EXPANSION:====
''%%echo {Z..A}%%'' \\
''%%echo data{1..6}%%'' \\
''%%echo a{A{1,2},B{3,4}}b%%'' \\

====Special Characters:====
''%%$,!,&, <space>%%'' \\
''%%\a,\b,\n,\r,\t%%'' \\

====DOUBLE QUOTING:====
  * Only these special characters are recognized: ''$'' ''\'' ''`''
    * parameter expansion; Ex: ''$1'', ''$MYVAR'', ''%%$((1+5))%%''
    * Character escaping and escape sequences; Ex: 
      * ''%%echo "The price is \$5.00"%%'' 
      * ''%%sleep 10; echo -e "Time's up\a"%%''
    * command substitutions; Ex: ''%%echo "the system: `uname -a`%%'' same as ''%%echo "the system: $(uname -a)%%''
  * These are suppressesed: 
    * word splitting; Ex: ls -l "two words.txt" where it's a single parameter, not 2!
    * pathname expansion; Ex:  ''*''
    * tilde expansion (home path); Ex:  ''~''
    * brace expansion; Ex: ''{1..5}''
====Escape Sequence:====
  * ''\a'' Bell (“Alert” - causes the computer to beep); Ex: echo -e "ring a bell\a"
  * ''\b'' Backspace; Ex: echo -e "ring a belll\bRing it again"
  * ''\n'' Newline. On Unix-like systems, this produces a linefeed; Ex: echo -e "Ring a bell\nRing it again"
  * ''\r'' Carriage return; Ex: echo -e "ring a bell\rRing it again"
  * ''\t'' Tab; Ex: echo -e "Ring a bell\tRing it again"
====SINGLE QUOTING:====
  * Suppresses any expansions! Treats every character literally!
====REGULAR EXPRESSIONS:====
  * Metacharacters: used to specify more complex matches.
    * Must be inclosed in single quotes!
    * ''%% ^ $ . [ ] { } - ? * + ( ) | \ %%''
      * ''%%.%%''; Ex: ''%%grep -h '.zip'%%'' at least one character and zip!
      * ''%%^%%''; Ex: ''%%grep -h '^zip'%%'' anything starting with zip; anchored at begining!
      * ''%%$%%''; Ex: ''%%grep -h 'zip$'%%'' anything ending with zip; anchored at end!
      * ''%%[]%%''; Ex: ''%%grep -h '[bg]zip'%%'' anything matching bzip or gzip anywhere withing the word.
        * ''%%grep '[^bg]zip'%%'' negation (^ withing []); anything not matching bzip or gzip at the beginning.
      * ''%%grep -h '^[A-Z].txt'%%'' anything starting with CAPS and endint with txt
        * ''%%grep -h '^[A-Za-z0-9].txt'%%''
        * ''%%grep -h '[-AZ]' dirlist*.txt'%%'' anything starting with __dash,A or Z__
  * Traditional ASCII Character range:
    * ''ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz''
  * POSIX Character Classes
    * can be used for both pathname expansion and regular expressions
    * When ''export LANG=en_US.UTF-8''
      * ''aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQrRsStTuUvVwWxXyYzZ''
    * ''%%[:alnum:]%%'' The alphanumeric characters. In ASCII, equivalent to:[A-Za-z0-9]
    * ''%%[:word:]%%'' The same as [:alnum:], with the addition of the underscore (_) character.
    * ''%%[:alpha:]%%'' The alphabetic characters. In ASCII, equivalent to:[A-Za-z]
    * ''%%[:blank:]%%'' Includes the space and tab characters.
    * ''%%[:cntrl:]%%'' The ASCII control codes. Includes the ASCII characters zerothrough thirty-one and 127.
    * ''%%[:digit:]%%'' The numerals zero through nine.
    * ''%%[:graph:]%%'' The visible characters. In ASCII, it includes characters 33through 126.
    * ''%%[:lower:]%%'' The lowercase letters.
    * ''%%[:punct:]%%'' The punctuation characters. In ASCII, equivalent to:[-!"#$%&'()*+,./:;<=>?@[\\\]_`{|}~]
    * ''%%[:print:]%%'' The printable characters. All the characters in [:graph:]plus the space character.
    * ''%%[:space:]%%'' The whitespace characters including space, tab, carriagereturn, newline, vertical tab, and form feed. In ASCII,equivalent to:[ \t\r\n\v\f]
    * ''%%[:upper:]%%'' The upper case characters.
    * ''%%[:xdigit:]%%'' Characters used to express hexadecimal numbers. In ASCII,equivalent to:[0-9A-Fa-f]
  * 2 flavors of regular expressions:
    * Basic Regular Expressions BRE (used above)
      * following metacharacters are recognized:
        * ''%%^ $ . [ ] *%%''
        * ''%%( ) { }%%'' treated as metacharacters when escaped with a backlash: ''%%\(somethingGoesHere\)%%''
    * Extended Regular Expressions ERE
      * following metacharacters are recognized:
        * escaping any characters with ''\'' causes them to be treated as literals.
        * ''%%^ $ . [ ] * ( ) { } ? + |%%''
          * ''?'' match an element 0 or 1 time.
          * ''*'' match an element 0 or more times.
          * ''+'' match an element 1 or more times.
          * ''{n}'' match exactly n times
          * ''{n,m}'' match element if it occurs >=n times but <=m times
          * ''{n,}'' match element if it occurs >=n times
          * ''{,m}'' match element if it occurs <=m times
====Notes:====
Rename file by removing curly backet: 

<code>
arr=($(ls Olivia*)); for i in "${arr[@]}"; do mv $i $(echo $i | sed -r 's/(\{|\})//g'); done''
</code>