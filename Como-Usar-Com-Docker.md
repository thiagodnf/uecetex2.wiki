Base o projeto no seu computador, abra o terminal na pasta do projeto e digite:

```sh
docker build -t uecetex2 .
docker run --rm -v .:/build  --name uecetex2 uecetex2
```