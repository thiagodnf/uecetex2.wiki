## Ubuntu 22.04

Primeiro, instale o LaTeX em seu computador. Recomendamos a instalação da versão completa, que pode ocupar cerca de 3,5 GB de espaço em disco.

```sh
sudo apt install texlive-full
```


Se você instalar o `texlive-lite` no macOS, será necessário instalar manualmente alguns pacotes essenciais com o comando:

```sh
sudo tlmgr install abntex2 glossaries paracol catchfile collection-fontsrecommended multirow algorithm2e ifoddpage relsize lipsum
```

Depois, basta executar:

```sh
make
```

Isso garante que seu ambiente esteja pronto para compilar o projeto corretamente.