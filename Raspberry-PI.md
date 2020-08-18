# Instalacja Solbo na Raspberry Pi

### Co potrzebujemy? 
- Mini komputer [Raspberry Pi](https://www.raspberrypi.org/) (popularna Malinka) systemem z raspbian,
- pobrane pakiety uruchomieniowe dla [.NET Core](https://dotnet.microsoft.com/download/dotnet-core/3.1),
- 10 min wolnego czasu.

### Instalacja pakietów [.NET Core](https://dotnet.microsoft.com/download/dotnet-core/3.1) 
- logujemy się do Malinki i robimy aktualizacje 
```
sudo apt-get update
sudo apt-get upgrade
```
- Wchodzimy na tę [stronę](https://dotnet.microsoft.com/download/dotnet-core/3.1) i kopiujemy aktualne linki do pobrania .NET ARM32/64 SDK i ASP.NET Core Runtime. Raspbian jest 32 bitowy i taką wersje wybieramy. (Jeśli instalujecie na malince UBUNTU 64bit, to wybieramy wersję x64) 

- Następnie w konsoli używamy `wget` i skopiowanego linka:
```
wget https://download.visualstudio.microsoft.com/download/pr/a92a6358-52c3-472b-ad6d-d2d80abdcef4/37a7551a4e2c9e455caed5ef777a8983/dotnet-sdk-3.1.401-linux-arm.tar.gz
wget https://download.visualstudio.microsoft.com/download/pr/5ed60e45-f93a-4a8b-ab92-4034fcf00618/cf2aafe9bc91f28bd4d7b7436c31e27e/aspnetcore-runtime-3.1.7-linux-arm.tar.gz
```
- Kolejnym krokiem jest utworzenie folderu i rozpakowanie plików:
```
mkdir dotnet-arm32
tar zxf dotnet-sdk-3.1.401-linux-arm.tar.gz -C $HOME/dotnet-arm32
tar zxf aspnetcore-runtime-3.1.7-linux-arm.tar.gz -C $HOME/dotnet-arm32
```
- Uruchamiamy komendy .NET Core w tym katalogu `dotnet-arm32`. Aby korzystać z polecenia `dotnet` tam gdzie potrzebujemy, wprowadzamy kilka drobnych zmian:
```
export DOTNET_ROOT=$HOME/dotnet-arm32
export PATH=$PATH:$HOME/dotnet-arm32
```
- Robimy szybki test komendą `dotnet –info` efektem powinno być: 

![](https://github.com/CryptoDevTV/SolBo/blob/master/Docs/images/solbo_rpi_dotnet_info.png)

- Instalacja i uruchomienie Solbo:
```
git clone https://github.com/CryptoDevTV/SolBo
cd SolBo/SolBo/SolBo.Agent
dotnet build *csproj
dotnet run
```

![](https://github.com/CryptoDevTV/SolBo/blob/master/Docs/images/solbo_rpi_run.jpg)

Autor: **Grzegorz**

