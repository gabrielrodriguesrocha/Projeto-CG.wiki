# Compilação Local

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

# Dependências

As dependências deste projeto são as seguintes:

Funcionalidade                  | Biblioteca
------------------------------- | ------------------------------------------
Carregamento de Mesh            | [assimp](https://github.com/assimp/assimp)
Física                          | [bullet](https://github.com/bulletphysics/bullet3)
Carregamento de Funções OpenGL  | [glad](https://github.com/Dav1dde/glad)
Janelas e Entrada               | [glfw](https://github.com/glfw/glfw)
Operações Matemáticas           | [glm](https://github.com/g-truc/glm)
Carregamento de Texturas        | [stb](https://github.com/nothings/stb)

## Instalação local

No caso de compilação utilizando bibliotecas locais, é necessário instalar as dependências `assimp`, `bullet`, `glfw` e `glm`. Os seguintes comandos dizem como instalar essas dependências usando os gerenciadores de pacote das distribuições Linux Ubuntu e Fedora. Os comandos potencialmente podem ser facilmente adaptados para macOS (utilizando `brew`). O caso de instalação em Windows fica como exercício para o leitor.

### Ubuntu:
```
sudo apt install libassimp-dev libbullet-dev libglm-dev libglfw3-dev
```

### Fedora:
```
sudo dnf install assimp-devel bullet-devel glm-devel glfw-devel mesa-libGL-devel 
```

## Instalação _standalone_

No caso de compilação _standalone_ é necessário clonar o repositório recursivamente: `git clone --recursive https://github.com/gabrielrodriguesrocha/Projeto-CG`. A ferramenta `cmake` é a única dependência para este caso.

# Execução

Após a compilação mencionada acima, basta efetuar um `make` na diretório inicial `.../Projeto-CG/make` e executar o projeto encontrado no diretório Build através de `./Projeto-CG/Build/prog`.

É possível movimentar a posição da câmera por meio das teclas `WASD` e modificar sua orientação com o mouse. Adicionalmente, a tecla `F` modifica a visão para uma segunda câmera que se encontra no topo do cenário.