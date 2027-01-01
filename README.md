# 👥 Organo

**English** · [Português](README.pt-BR.md)

A **React** page for building teams. You fill in a person's name, role, photo and team, and their card appears in the section of the chosen team.

I built it in August 2023 to study React, following Alura's course [React: desenvolvendo com JavaScript](https://www.alura.com.br/curso-online-react-desenvolvendo-javascript) (React: developing with JavaScript). The page is in Portuguese.

| Form | Teams |
|---|---|
| <img src="public/imagens/print_tela_1.png" width="400" alt="Page with the Organo banner and the form with the name, role, image and team fields"> | <img src="public/imagens/print_tela_2.png" width="400" alt="Cards of six fictional people, split into the Front-End, Data Science and Devops teams, each with its own color"> |

## How it works

- There are seven teams, each with its own color: Programming, Front-End, Data Science, Devops, UX and Design, Mobile, and Innovation and Management.
- Name, role and team are required. The photo is optional and is added by its image address (URL).
- A team only appears on the page after it gets its first person.
- The cards are kept only in the page's memory and disappear when you reload it.

## Components

The list of people is kept in the `App` state (`useState`). The form sends the new person to `App`, which gives each team only its own people.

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

| Component | What it does |
|---|---|
| [`Banner`](src/componentes/Banner) | Top of the page |
| [`Formulario`](src/componentes/Formulario) | The form. Keeps what was typed and sends the new person to `App` |
| [`CampoTexto`](src/componentes/CampoTexto), [`ListaSuspensa`](src/componentes/ListaSuspensa), [`Botao`](src/componentes/Botao) | Text field, dropdown list and button of the form |
| [`Time`](src/componentes/Time) | Section of a team, with its color and its people |
| [`Colaborador`](src/componentes/Colaborador) | Team member card with photo, name and role |

## Running the project

You need [Node.js](https://nodejs.org) 16 or later (tested on 16.17 and 24).

```bash
git clone https://github.com/Igorbrito77/Clube-ReactJS.git
cd Clube-ReactJS
npm install
npm start
```

The page opens at http://localhost:3000.

### With Docker

On Linux, with Docker and `make` installed, you can run it without installing Node:

```bash
make run
```

The command creates the image, installs the dependencies and starts the page at the same address. After the first time, `make server-dev` is enough.

## Next steps

- Save the cards in the browser, so they don't disappear on reload
- Edit and delete cards
- Publish the page
