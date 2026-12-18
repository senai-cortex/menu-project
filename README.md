# Kurohana Sushi House: Cardápio Digital

Cardápio digital de um restaurante japonês, com visual vintage (bordô escuro, tipografia de jornal antigo), preços em ienes e um painel de administração para editar os pratos. Feito só com **HTML, CSS e JavaScript puro**, sem frameworks.

**Stack:** HTML · CSS · JavaScript · JSON

## Funcionalidades

**Cardápio (`index.html`):**

- Busca de pratos pelo nome.
- Filtros por categoria, preço e avaliação.
- Ordenação dos resultados.
- Modal com os detalhes de cada prato.
- Layout responsivo para celular, tablet e desktop.

**Painel admin (`admin.html`):**

- Criar, editar e remover pratos com validação dos campos.
- Importar um `menu.json` e exportar a versão atualizada (`menu.updated.json`).

## Como rodar

O cardápio carrega os dados com `fetch("data/menu.json")`, e isso não funciona abrindo o HTML direto pelo explorador de arquivos. Rode um servidor local na raiz do projeto:

**Com Python:**

```bash
python -m http.server 8080
```

Depois acesse:

- Cardápio: http://localhost:8080/index.html
- Painel admin: http://localhost:8080/admin.html

**Com VS Code:** instale a extensão **Live Server**, clique com o botão direito no `index.html` e escolha *Open with Live Server*.

## Como atualizar o cardápio

1. Abra `admin.html`.
2. Crie, edite ou remova os pratos.
3. Clique em exportar para baixar o JSON atualizado.
4. Substitua `data/menu.json` pelo arquivo baixado e publique de novo.

## Formato do `data/menu.json`

| Campo | Conteúdo |
|---|---|
| `meta.restaurantName` | Nome do restaurante |
| `meta.currency` | Moeda (JPY) |
| `meta.locale` | Idioma/formatação |
| `meta.lastUpdated` | Data da última atualização |
| `categories[]` | `id`, `name`, `order` |
| `items[]` | `id`, `categoryId`, `name`, `price`, `image`, `rating`, `description` |

## Estrutura

| Arquivo | O que é |
|---|---|
| `index.html` | Cardápio público |
| `admin.html` | Painel para editar os itens e exportar o JSON |
| `data/menu.json` | Fonte única de dados (categorias e itens) |
| `assets/css/styles.css` | Tema, layout, responsividade e acessibilidade |
| `assets/js/app.js` | Busca, filtros, ordenação e modal do cardápio |
| `assets/js/admin.js` | Cadastro local, validação, importação e exportação do JSON |
| `assets/js/utils.js` | Funções compartilhadas |
| `prd.md` | Documento de requisitos do produto (PRD) |
| `docs/diagramas/` | Diagramas UML em Mermaid |

## Documentação

- [PRD: requisitos do produto](prd.md)
- Diagramas (o GitHub mostra os arquivos `.mmd` como texto; para ver o desenho, cole o conteúdo no [Mermaid Live](https://mermaid.live)):
  - [Caso de uso: listagem](docs/diagramas/diagrama-caso-de-uso-listagem.mmd)
  - [Caso de uso: cenário](docs/diagramas/diagrama-caso-de-uso-cenario.mmd)
  - [Diagrama de classes](docs/diagramas/diagrama-de-classe.mmd)
  - [Sequência: usuário](docs/diagramas/diagrama-sequencia-usuario.mmd)
  - [Sequência: admin](docs/diagramas/diagrama-sequencia-admin.mmd)

## Deploy

Por ser um site estático, pode ser publicado no GitHub Pages, Netlify ou Vercel.
