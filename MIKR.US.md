Po założeniu konta w serwisie [MIKR.US](https://mikr.us/):
- [Reflink Tadzia](https://mikr.us/?r=b573)
- [Reflink Tomka](https://mikr.us/?r=b620)

 i zalogowaniu się poprzez `SSH` na swojego VPS, należy wykonać kolejno poniższe komendy, lub zapisać plik jako skrypt i go uruchomić:

```
#!/bin/bash -x

apt-get -y update
apt-get -y upgrade

cd /
mkdir /install
mkdir /install/dotnet
cd /install/dotnet

wget https://download.visualstudio.microsoft.com/download/pr/4f9b8a64-5e09-456c-a087-527cfc8b4cd2/15e14ec06eab947432de139f172f7a98/dotnet-sdk-3.1.401-linux-x64.tar.gz
wget https://download.visualstudio.microsoft.com/download/pr/e42ed5c3-d7a3-404d-a242-cfd10ef626ff/b723e456ffaf60b6df6c6d5b0a792aba/dotnet-runtime-3.1.7-linux-x64.tar.gz


mkdir $HOME/dotnet-x64
tar vzxf /install/dotnet/dotnet-sdk-3.1.401-linux-x64.tar.gz -C $HOME/dotnet-x64
tar vzxf /install/dotnet/dotnet-runtime-3.1.7-linux-x64.tar.gz -C $HOME/dotnet-x64

export DOTNET_ROOT=$HOME/dotnet-x64
export PATH=$PATH:$HOME/dotnet-x64

dotnet —info

git clone https://github.com/CryptoDevTV/SolBo
cd SolBo/SolBo/SolBo.Agent
dotnet build *csproj
dotnet run
```

Efekt poprawnego uruchomienia bota na tym VPS:

![](https://github.com/CryptoDevTV/SolBo/blob/master/Docs/images/solbo_mikrus.PNG)

**Aktualny koszt serwera to 35zł/rok (tak, dobrze przeczytałeś - za rok)**

Autor: **Tadziu**