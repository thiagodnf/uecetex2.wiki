<img src="https://upload.wikimedia.org/wikipedia/commons/7/70/Docker_logo.png" alt="Docker Logo" width="400px">
<br><br/>

**🚀 Step 1: Requisitos**

Instale Docker no seu computador. Acesse [docs.docker.com/engine/install](https://docs.docker.com/engine/install) e siga as instruções conforme seu sistema operacional.

**📥 Step 2: Baixe**

Clone ou baixe o projeto no seu computador.

**📂 Step 3: Navegue**

No terminal, navegue até a pasta do projeto.

**🛠️ Step 4: Execute**

Execute os comandos abaixo:

```sh
docker build -t uecetex2 .
docker run --rm -v "$(pwd)":/build --name uecetex2 uecetex2
```

Se tudo correu bem, você verá um `documento.pdf` na pasta raiz do projeto.