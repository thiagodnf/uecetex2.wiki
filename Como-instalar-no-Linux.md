# Ubuntu 14.04

1. Instale os seguintes pacotes do Latex na linha de comando:
```sh
sudo apt-get install texlive texlive-latex-extra texlive-lang-portuguese texlive-publishers texlive-science`
```
2. Compile na linha de comando:
```sh
make
```
Se o erro:
```sh
! LaTeX Error: Command \su@ExpandTwoArgs already defined.
               Or name \end... illegal, see p.192 of the manual.
```
Aparecer na hora de compilar você deve acessar
```sh
sudo gedit /usr/share/texlive/texmf-dist/tex/latex/substr/substr.sty
```
