
# 1º passo

instalar o Node Package Manager (npm):

    $  sudo apt-get install npm

para verificar se foi corretamente instalado:

    $  npm -v

    3.5.2

### Opção 1 (instalar nodejs v4.2.6)
instalar o nodejs:

    $  sudo apt-get install nodejs-legacy

para verificar se foi corretamente instalado:

    $  node -v

    v4.2.6

### Opção 2 (instalar nodejs v10.15.3)
Fazer o download atravez da pagina:
    [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

Na pasta do download

    $  tar xf node-v10.15.3-linux-x64.tar.xz
    $  cd node-v10.15.3-linux-x64/bin/
    $  sudo ln -s node /usr/bin/node

para verificar se foi corretamente instalado:

    $  node -v

    v10.15.3