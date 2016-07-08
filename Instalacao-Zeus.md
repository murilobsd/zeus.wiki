#Instalação do zeus

Instalação do Zeus Para você instalar o **zeus**, primeiro selecione seu sistema:
- [Linux](#linux)
- [Mac](#mac)
- [Windows](#windows)

**Requisitos básicos**

- Python 3.+
- Pip
- Mongo DB

Linux
-----

Verificar se você ja tem o python instalado.
```
    python --version
```

Se não tiver o python instalado é só instalar pelo gerenciador de pacotes do seu S.O.
- Debian/Ubuntu
```
    sudo apt-get install python3
```
- Fedora
```
    sudo yum install -y python3
```
- SUSe
```
    sudo zypper install python3
```

Para instalar o **zeus** é recomendável que você baixe direto do [repositório oficial](https://github.com/murilobsd/zeus) | **Versão de Desenvolvimento**

```
    git clone https://github.com/murilobsd/zeus.git
```

ou se preferir uma **versão estável**
```
    pip install -U zeus-lab804
```

Instalar o MongoDB
- Debian/Ubuntu
```
    sudo apt-get install mongodb
```
- Fedora
```
    sudo yum install -y mongodb-org mongodb-org-server mongodb-org-shell mongodb-org-mongos mongodb-org-tools
```
- SUSe
```
    sudo zypper install mongodb-org mongodb-org-server mongodb-org-shell mongodb-org-mongos mongodb-org-tools
```

Entrar na pasta do projeto
```
    cd zeus
```

Instalar todas as dependências do zeus
```
    python setup.py install --force
```

Pronto o **zeus** já está instalado no seu Sistema ;D

Mac
-----

Verificar se você ja tem o python instalado.
```
    python --version
```

Para instalar o **zeus** é recomendável que você baixe direto do [repositório oficial](https://github.com/murilobsd/zeus) | **Versão de Desenvolvimento**

```
    git clone https://github.com/murilobsd/zeus.git
```

ou se preferir uma **versão estável**
```
    pip install -U zeus-lab804
```

Instalar o MongoDB

-Mac OS X version 10.7 (Lion) ou mais recente
```
brew update
brew install mongodb
```

Entrar na pasta do projeto
```
    cd zeus
```

Instalar todas as dependências do zeus
```
    python setup.py install --force
```

Pronto o **zeus** já está instalado no seu Sistema ;D

Windows
-----

Instalar o python 3.+ no windows baixar o python por [**este link**](https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe)
e instalar normalmente

Verificar se o python foi instalado com êxito
```
    python --version
```

Para instalar o **zeus** é recomendável que você baixe direto do [repositório oficial](https://github.com/murilobsd/zeus) | **Versão de Desenvolvimento**

```
    git clone https://github.com/murilobsd/zeus.git
```

ou se preferir uma **versão estável**
```
    pip install -U zeus-lab804
```

Instalar o MongoDB
Clicar neste link de [**Download**](https://www.mongodb.com/dr/fastdl.mongodb.org/win32/mongodb-win32-x86_64-2008plus-ssl-3.2.7-signed.msi/download)
E instalar normalmente

Entrar na pasta do projeto
```
    cd zeus
```

Instalar todas as dependências do zeus
```
    python setup.py install --force
```

Pronto o **zeus** ja está instalado no seu Sistema ;D

**agora é hora de mudar o mundo ;D**