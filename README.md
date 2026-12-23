# Scala Labs

Notas, exercícios e exemplos em português para aprender Scala. Por enquanto, o lab cobre os primeiros passos. O [roadmap](notes/roadmap.md) mostra o que vem depois.

Você pode ler no [site do lab](https://caramelotech.com.br/labs/scala/) ou direto aqui, na pasta `notes/`.

## Conteúdo

| Seção       | Escopo                                                      |
| ----------- | ----------------------------------------------------------- |
| Fundamentos | Ambiente, primeiros passos e base da linguagem              |
| Prática     | Exercícios e projetos para aplicar os conteúdos do lab      |
| Roadmap     | Trilha de estudos de Scala, do primeiro programa à produção |
| Recursos    | Materiais externos para aprofundamento                      |

## Estrutura do repositório

```text
scala-labs/
├── notes/           -> Notas em Markdown puro publicadas no Caramelo Labs
│   ├── fundamentos/ -> Primeiros passos com Scala
│   └── pratica/     -> Exercícios e projetos propostos
├── examples/        -> Exemplos de código Scala (projetos Scala CLI) prontos para executar
├── sidebar.json     -> Ordem das seções no hub
├── .github/         -> Automações do repositório
└── LICENSE
```

O site é montado por outro repositório, o [hub dos labs](https://github.com/caramelotech/labs), que busca as notas daqui.

## Como estudar

1. Comece pelo [site do lab](https://caramelotech.com.br/labs/scala/) ou pelas notas em `notes/`
2. Siga a ordem sugerida em `sidebar.json`
3. Use `examples/` para ver implementações prontas
4. Pratique com os [exercícios](notes/pratica/01-exercicios.md)
5. Escolha um dos [projetos](notes/pratica/02-projetos.md) e construa o seu

## Escrevendo notas

As notas em `notes/` são Markdown puro, sem frontmatter (o bloco de metadados no topo do arquivo):

- A primeira linha da nota deve ser o título: `# Título da Nota`
- Use prefixo numérico no nome do arquivo para controlar a ordem: `01-introducao.md`, `02-conceitos.md`
- Agrupe conteúdos por tema em subpastas
- Imagens ficam junto das notas e usam caminho relativo
- Links internos publicados no hub usam o caminho completo: `/labs/scala/<secao>/<arquivo-com-prefixo>/`

Ao criar uma nova subpasta de tema, adicione a seção correspondente em `sidebar.json`.

## Como contribuir

O [guia de contribuição](https://github.com/caramelotech/.github/blob/main/.github/CONTRIBUTING.md) da Caramelo Tech mostra o caminho do fork ao pull request. Neste lab, siga também estes pontos:

- Escreva em português, com exemplos curtos, e explique o porquê além do como
- Em `examples/`, crie um projeto Scala CLI por conceito, com um `README.md` que explique o objetivo e o resultado esperado. O código precisa rodar com `scala run .` no Scala 3 e estar formatado com `scala fmt`. Não versione as pastas `.scala-build/`, `.bsp/` e `target/`
- Em cada exercício, informe o objetivo, o nível (iniciante, intermediário ou avançado) e os critérios de sucesso em checklist
- Em cada projeto, informe o objetivo, os requisitos em checklist e um exemplo de entregável

Dá para revisar as notas direto no GitHub. Se quiser ver como ficam no site, clone o [hub](https://github.com/caramelotech/labs) ao lado deste repositório e rode dentro dele:

```bash
npm install
npm run fetch:local
npm run dev
```

Um projeto [Caramelo Tech](https://caramelotech.com.br).
