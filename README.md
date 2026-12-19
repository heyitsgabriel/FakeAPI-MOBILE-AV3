# FakeAPI Mobile — Consumo de API com Ionic

Aplicativo mobile desenvolvido na disciplina de Desenvolvimento de Aplicativos Mobile da **UNISUAM** (Avaliação Formadora 3), construído com **Ionic**, **Angular** e **TypeScript**. O app consome a [Fake Store API](https://fakestoreapi.com) para exibir produtos de um e-commerce fictício.

## Funcionalidades

O app é organizado em abas (template `Tabs` do Ionic):

- **Tab 1 — Identificação:** dados acadêmicos do desenvolvedor;
- **Tab 2 — Produto:** exibição detalhada de um produto por vez, com navegação sequencial (anterior/próximo) pela lista vinda da API;
- **Tab 3 — Listagem:** todos os produtos disponíveis na API, com opção de exibir/ocultar a lista;
- **Consumo de API REST:** requisições HTTPS à Fake Store API, com manipulação dos dados em JSON.

## Tecnologias

- [Ionic Framework](https://ionicframework.com) (v7/v8)
- [Angular](https://angular.io)
- [TypeScript](https://www.typescriptlang.org)
- [Fake Store API](https://fakestoreapi.com) — backend simulado

## Como executar

Pré-requisitos: [Node.js](https://nodejs.org) e [Ionic CLI](https://ionicframework.com/docs/cli) instalados.

```bash
# Clone o repositório
git clone https://github.com/heyitsgabriel/FakeAPI-MOBILE-AV3.git

# Acesse a pasta do projeto
cd FakeAPI-MOBILE-AV3

# Instale as dependências
npm install

# Execute no navegador
ionic serve
```

## Desenvolvedor

**Gabriel da Silva Rocha** — Análise e Desenvolvimento de Sistemas, UNISUAM (unidade Bonsucesso), turma ADS0301M.

---

*Projeto realizado para fins acadêmicos na UNISUAM.*
