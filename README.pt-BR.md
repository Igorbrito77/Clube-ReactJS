# 👥 Organo

[English](README.md) · **Português**

Página em **React** para montar times. Você preenche nome, cargo, foto e time de uma pessoa, e o card dela aparece na seção do time escolhido.

Desenvolvi em agosto de 2023, para estudar React, acompanhando o curso [React: desenvolvendo com JavaScript](https://www.alura.com.br/curso-online-react-desenvolvendo-javascript), da Alura.

| Formulário | Times |
|---|---|
| <img src="public/imagens/print_tela_1.png" width="400" alt="Página com o banner do Organo e o formulário com os campos nome, cargo, imagem e time"> | <img src="public/imagens/print_tela_2.png" width="400" alt="Cards de seis pessoas fictícias, separados nos times Front-End, Data Science e Devops, cada um com sua cor"> |

## Como funciona

- São sete times, cada um com sua cor: Programação, Front-End, Data Science, Devops, UX e Design, Mobile, Inovação e Gestão.
- Nome, cargo e time são obrigatórios. A foto é opcional e entra pelo endereço da imagem (URL).
- Um time só aparece na página depois de receber a primeira pessoa.
- Os cards ficam só na memória da página e somem ao recarregar.

## Componentes

A lista de pessoas fica no estado do `App` (`useState`). O formulário envia a pessoa nova para o `App`, que entrega a cada time só as pessoas dele.

```mermaid
graph TD
    App --> Banner
    App --> Formulario
    App --> Time
    Formulario --> CampoTexto
    Formulario --> ListaSuspensa
    Formulario --> Botao
    Time --> Colaborador
```

| Componente | O que faz |
|---|---|
| [`Banner`](src/componentes/Banner) | Topo da página |
| [`Formulario`](src/componentes/Formulario) | Guarda o que foi digitado e envia a pessoa nova ao `App` |
| [`CampoTexto`](src/componentes/CampoTexto), [`ListaSuspensa`](src/componentes/ListaSuspensa), [`Botao`](src/componentes/Botao) | Campos e botão do formulário |
| [`Time`](src/componentes/Time) | Seção de um time, com a cor e as pessoas dele |
| [`Colaborador`](src/componentes/Colaborador) | Card com foto, nome e cargo |

## Como executar

Precisa do [Node.js](https://nodejs.org) 16 ou mais novo (testado no 16.17 e no 24).

```bash
git clone https://github.com/Igorbrito77/Clube-ReactJS.git
cd Clube-ReactJS
npm install
npm start
```

A página abre em http://localhost:3000.

### Com Docker

No Linux, com Docker e `make` instalados, dá para rodar sem instalar o Node:

```bash
make run
```

O comando cria a imagem, instala as dependências e inicia a página no mesmo endereço. Nas próximas vezes, basta `make server-dev`.

## Próximos passos

- Guardar os cards no navegador, para não sumirem ao recarregar
- Editar e excluir cards
- Publicar a página
