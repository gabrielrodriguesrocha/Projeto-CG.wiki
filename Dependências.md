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
sudo dnf install assimp-devel bullet-devel glm-devel glfw-devel
```

## Instalação _standalone_

No caso de compilação _standalone_ é necessário clonar o repositório recursivamente: `git clone --recursive https://github.com/gabrielrodriguesrocha/Projeto-CG`. A ferramenta `cmake` é a única dependência para este caso.

## Instalação _web_

Como JavaScript é uma linguagem interpretada, nada precisa ser instalado como dependência em si. Porém, é necessário executar algum servidor Web pela forma como o carregamento de modelos foi implementado. Python possui um módulo de servidor HTTP muito simples que pode ser utilizado.