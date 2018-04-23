# Compilação local

Instaladas as [dependências](https://github.com/gabrielrodriguesrocha/Projeto-CG/wiki/Dependências), basta executar `make` na pasta raiz do projeto e o executável será gerado na pasta `Build`.

## Compilação _standalone_

As instruções de compilação são idênticas àquelas descritas no repositório [Glitter](https://github.com/Polytonic/Glitter). Se o repositório foi clonado sem a flag `--recursive`, é necessário obter o submódulos manualmente, por meio do comando `git submodule update --recursive --remote`.

### Linux

Para compilar o projeto, é necessário executar os seguintes comandos:
```
cd Build
cmake ..
make -jN
```
Onde `N` é o número de núcleos do processador onde a compilação acontecerá.

### macOS

A compilação neste caso requer o [Xcode](https://developer.apple.com/xcode/) e possui instruções semelhantes:
```
cd Build
cmake -G "Xcode" ..
make -jN
```
### Windows

A compilação neste caso requer o [Visual Studio Community](https://www.visualstudio.com/pt-br/vs/community/) com as extensões de VC++:
```
cd Build
cmake -G "Visual Studio 15" ..
cmake -G "Visual Studio 15 Win64" ..
```
O que será gerado pelo `cmake` não é um Makefile mas sim uma solução do Visual Studio. Para compilar, é necessário abrir o arquivo `Dist.sln` gerado e compilar o projeto.

## Compilação _web_

É JavaScript! Execute `python -m http.server` (no caso de Python 3) ou `python -m SimpleHTTPServer` e abra `localhost:8000/Web` em seu navegador.