# Projeto de Crescimento — Estágio → Júnior

---

## Objetivo

Este documento serve como guia de evolução técnica para um desenvolvedor em transição do nível estagiário para júnior. O crescimento será acompanhado tarefa a tarefa, com revisão de código a cada PR.

O foco é garantir que o desenvolvedor não apenas entregue funcionalidades, mas compreenda os fundamentos que sustentam cada decisão: estrutura de componentes, fluxo de dados, estilização, e integração com serviços externos. A dificuldade aumenta de forma intencional e gradual.

---

## Arquitetura e Natureza do Projeto

### A Aplicação

**World Explorer** — um catálogo interativo de países do mundo, construído como uma React SPA.

O usuário pode navegar por países, visualizar detalhes como bandeira, população, região e idiomas, marcar países como "visitados" ou "quero visitar", e filtrar/buscar dentro dessas listas. A aplicação consome a [REST Countries API](https://restcountries.com/), uma API pública, gratuita e sem necessidade de autenticação — o que elimina qualquer necessidade de infraestrutura de backend.

A escolha de países como domínio é deliberada: o dado é rico o suficiente para justificar múltiplas telas e estados, mas simples o suficiente para não distrair do aprendizado técnico.

### Stack

- **React** (Vite, SPA mode)
- **Styled Components** — utilizado nas primeiras tarefas, para fixar o modelo mental de CSS-in-JS e escopo de estilos
- **Tailwind CSS** — introduzido em um ponto de inflexão definido nas tarefas, após a base estar consolidada
- **React Router** — para navegação entre telas
- **Context API** — para estado global de países favoritados
- **REST Countries API** — `https://restcountries.com/v3.1`

### Execução

O projeto roda inteiramente local via `npm run dev`. Sem build de produção, sem deploy, sem variáveis de ambiente obrigatórias.

---

## Tarefas

---

### T01 — Scaffold do projeto

Inicializar o projeto com Vite + React. Configurar o Styled Components. Criar a estrutura inicial de pastas: `components/`, `pages/`, `hooks/`, `services/`. Garantir que a aplicação sobe localmente sem erros.

---

### T02 — Primeiro componente: Card de país

Criar um componente `CountryCard` que recebe via props o nome do país, a bandeira (URL) e a região. Renderizá-lo em `App.jsx` com dados estáticos (hardcoded). Estilizar com Styled Components: o card deve ter borda, espaçamento interno, e exibir a bandeira como imagem.

---

### T03 — Lista de cards com dados mockados

Criar uma lista de pelo menos 6 países mockados em um arquivo `mock/countries.js`. Renderizar a lista de `CountryCard` em um componente `CountryList`, passando os dados via props. Entender o uso de `.map()` para renderização de listas e a obrigatoriedade da prop `key`.

---

### T04 — Integração com a API REST Countries

Criar o arquivo `services/countriesService.js` com a função que busca todos os países na REST Countries API. Em `App.jsx`, realizar a chamada com `useEffect` e `useState`, substituindo os dados mockados pelos dados reais. Tratar os estados de loading e erro com feedback visual simples.

---

### T05 — Extração de um custom hook

Mover a lógica de fetch (estado, efeito, tratamento de erro) para um hook customizado `useCountries`. O componente que o consome deve ficar limpo: apenas chama o hook e renderiza. Compreender a separação entre lógica e apresentação.

---

### T06 — Campo de busca com estado controlado

Adicionar um campo de busca na tela principal. Ao digitar, filtrar os países exibidos pelo nome. O estado do input deve viver no componente pai e ser passado como prop para os componentes filhos que precisam dele. Entender o conceito de estado controlado e fluxo unidirecional de dados.

---

### T07 — Filtro por região

Adicionar um seletor (dropdown) para filtrar países por região (África, Américas, Ásia, Europa, Oceania). O filtro deve funcionar em conjunto com a busca por nome — ou seja, os dois filtros atuam simultaneamente. Pensar na composição de múltiplos estados.

---

### T08 — React Router: tela de detalhes

Instalar e configurar o React Router. Criar a rota `/country/:code` e a página `CountryDetail`. Ao clicar em um `CountryCard`, navegar para a tela de detalhes do país. Na tela de detalhes, buscar os dados do país pelo `cca3` code na API e exibir: bandeira grande, nome, capital, população, área, idiomas e moedas. Adicionar botão de voltar.

---

### T09 — Migrando para Tailwind CSS

Instalar e configurar o Tailwind CSS no projeto. Migrar os estilos do `CountryCard` e do `CountryList` de Styled Components para classes Tailwind. Os demais componentes ainda podem permanecer em Styled Components temporariamente. O objetivo é sentir a diferença entre os dois modelos na prática.

---

### T10 — Migração completa para Tailwind

Concluir a migração: todos os componentes e páginas devem estar estilizados com Tailwind. Remover o Styled Components do projeto. A aplicação deve ter aparência consistente ao final.

---

### T11 — Página de favoritos com Context API

Criar um `FavoritesContext` que armazena a lista de países favoritados pelo usuário. Adicionar um botão de "favoritar" no `CountryCard` e na `CountryDetail`. Criar a rota `/favorites` com a página `FavoritesPage`, que lista os países favoritados. O estado deve persistir enquanto a sessão estiver aberta (sem localStorage por ora).

---

### T12 — Persistência com localStorage

Fazer com que a lista de favoritos persista entre sessões usando `localStorage`. A sincronização deve acontecer dentro do próprio contexto: ao inicializar, lê do storage; ao atualizar, grava no storage. O restante da aplicação não deve saber que o storage existe.

---

### T13 — Layout responsivo

Revisar toda a aplicação e garantir que ela funciona bem em telas menores (mobile-first). Usar as classes responsivas do Tailwind (`sm:`, `md:`, `lg:`). O grid de cards deve colapsar para uma coluna em mobile. A navbar deve se adaptar. Testar no DevTools do navegador.

---

### T14 — Tratamento de erros e estados vazios

Revisitar todos os pontos da aplicação onde algo pode falhar ou estar vazio: API fora do ar, busca sem resultados, lista de favoritos vazia, país não encontrado. Cada situação deve ter um feedback visual adequado — não apenas ausência de conteúdo.

---

### T15 — Refatoração final e organização do código

Revisar o projeto completo com um olhar crítico: há lógica duplicada? Componentes grandes demais? Nomes que não comunicam bem? Imports desorganizados? Realizar uma refatoração orientada à legibilidade e manutenibilidade. Nenhuma funcionalidade nova — apenas o código ficando melhor.
