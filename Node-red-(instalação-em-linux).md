Testado em ubuntu 16.04LTS

# 1º passo

instalar o Node Package Manager (npm):

    $  sudo apt-get install npm

para verificar se foi corretamente instalado:

    $  npm -v

    3.5.2

### Opção 1 (instalar nodejs v4.2.6) mais fácil mas não se se funciona pq é uma versão mais antiga que a recomendada para o Node Red - testar
instalar o nodejs:

    $  sudo apt-get install nodejs-legacy

para verificar se foi corretamente instalado:

    $  node -v

    v4.2.6

### Opção 2 (instalar nodejs v10.15.3)
Fazer o download atravez da pagina:
    [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

No meu caso para [Linux(x64)](https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-x64.tar.xz)

Na pasta do download

    (no meu caso com a versão node-v10.15.3-linux-x64)
    $  tar xf node-v10.15.3-linux-x64.tar.xz
    $  sudo ln -s `pwd`node-v10.15.3-linux-x64/bin/node /usr/bin/node

para verificar se foi corretamente instalado:

    $  node -v

    v10.15.3


***

# 2º passo (Instalar o [Node Red](https://nodered.org/docs/getting-started/))
Instalar:

    $  sudo npm install -g --unsafe-perm node-red

para verificar se foi corretamente instalado:

    $  node-red --help

    Node-RED v0.20.3
    ...


***

# 3º passo (Opcional)
Permitir a porta no firewall:

    $ sudo ufw allow 1880