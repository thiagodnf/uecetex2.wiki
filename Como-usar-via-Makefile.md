## Ubuntu 22.04

Recomendamos a instalação da versão completa do LaTeX em seu computador. O processo baixa cerca de 3,5 GB da internet e exige aproximadamente 6,5 GB de espaço em disco.

```sh
sudo apt install texlive-full make
```

## MacOS

Se você instalar o `texlive-lite` no macOS, será necessário instalar manualmente alguns pacotes essenciais com o comando:

```sh
sudo tlmgr install abntex2 glossaries paracol catchfile collection-fontsrecommended multirow algorithm2e ifoddpage relsize lipsum
```

Depois, basta executar:

```sh
make
```

Isso garante que seu ambiente esteja pronto para compilar o projeto corretamente.