## Ubuntu 22.04

Recomendamos a instalação da versão completa do LaTeX em seu computador. O processo baixa cerca de 3,5 GB da internet e exige aproximadamente 6,5 GB de espaço em disco.

```sh
sudo apt install texlive-full make
```

Entretanto, este processo pode levar muito tempo dependendo do desempenho da sua máquina. Alguns usuários relatam que esse processo pode chegar a 5 horas. A solução mais simples (e que costuma funcionar) é apenas pressionar `Enter` repetidamente até que a instalação continue.

Finalmente, você pode acessar a pasta do projeto usando o Terminal e digitar:

```sh
make
```

## MacOS

Se você instalar o `texlive-lite` no macOS, será necessário instalar manualmente alguns pacotes essenciais com o comando:

```sh
sudo tlmgr install abntex2 glossaries enumitem paracol catchfile algorithms collection-fontsrecommended multirow algorithm2e ifoddpage relsize lipsum
```

Depois, basta executar:

```sh
make
```

Isso garante que seu ambiente esteja pronto para compilar o projeto corretamente.