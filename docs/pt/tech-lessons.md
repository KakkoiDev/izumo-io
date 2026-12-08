# Aulas Técnicas

## Fase 1: A Bancada (Configuração do Ambiente)

Instale as ferramentas antes do primeiro corte

> Um artesão prepara a bancada antes de começar a primeira peça

- [T01: Configuração do Ambiente](lessons/t01.md) - Instale VS Code, Node.js, Git e um navegador. Verifique pelo terminal. Escreva hello.html e veja rodar.

## Fase 2: A Linha de Comando (Terminal)

Linha direta com a máquina - texto vence cliques em escala

> Botões são para turistas. Comandos são para residentes

- [T02: Terminal do Zero](lessons/t02.md) - Navegar, criar, apagar arquivos. Ler o manual. Aprender o PATH e truques de velocidade.
- [T03: Pipes & Ferramentas Poderosas](lessons/t03.md) - stdin/stdout/stderr, pipes, grep/find/sed/awk, encadeamento, scripts shell pequenos.

## Fase 3: O Livro (HTML/CSS)

Estrutura e decoração, nenhum JavaScript

> Como construir um livro: esqueleto (HTML) e design (CSS)

- [T04: Hello World](lessons/t04.md) - Sua primeira página web. Crie um arquivo, abra num navegador.
- [T05: Tags HTML](lessons/t05.md) - Os blocos de construção: cabeçalhos, parágrafos, listas, links, imagens.
- [T06: Formulários HTML e Blocos](lessons/t06.md) - HTML interativo: input, select, textarea, validação, details/summary.
- [T07: Fundamentos de CSS](lessons/t07.md) - Deixando as coisas bonitas: seletores, cores, fontes, box model.
- [T08: Layout com CSS](lessons/t08.md) - Organizando a página: flexbox, grid, design responsivo, media queries.
- [T09: CSS no Limite](lessons/t09.md) - Interatividade pura em CSS: animações, transições, :target, accordion/tabs.

## Fase 4: O Cérebro (JavaScript)

Adicionando pensamento e interação à página

> Como adicionar músculos e um cérebro ao seu livro

- [T10: Introdução ao JavaScript](lessons/t10.md) - Primeiros passos com JS: console.log, variáveis, tipos, funções.
- [T11: Manipulação do DOM](lessons/t11.md) - Controlando a página: querySelector, createElement, eventos.
- [T12: Formulários e Dialog](lessons/t12.md) - Lidando com entrada do usuário: validação de form em JS, elemento dialog.
- [T13: Estruturas de Dados](lessons/t13.md) - Organizando informação: arrays, objetos, loops, listas dinâmicas.
- [T14: Persistência](lessons/t14.md) - Lembrando dados: localStorage, JSON parse/stringify.
- [T15: Fetch API](lessons/t15.md) - Falando com servidores: requisições HTTP, async/await, promises.
- [T16: Site Dinâmico: Roteamento](lessons/t16.md) - Uma página, várias visualizações: hash routing, componentes, estado.
- [T17: Site Dinâmico: Offline](lessons/t17.md) - Funciona sem internet: service workers, PWA, cache.
- [T18: Site Dinâmico: Acabamento](lessons/t18.md) - Qualidade de produção: performance, lazy loading, tratamento de erros.

## Fase 5: A Máquina do Tempo (Git e GitHub)

Rastreie cada mudança, colabore sem pisar no pé um do outro

> Git é sua máquina do tempo. GitHub é a oficina compartilhada onde os viajantes do tempo se encontram

- [T19: Fundamentos de Git](lessons/t19.md) - A máquina do tempo: três áreas, commits, branches, desfazer sem medo.
- [T20: GitHub e Colaboração](lessons/t20.md) - A oficina compartilhada: remotes, push/pull, GitHub Flow, pull requests.
- [T41: Your GitHub Account](lessons/t41.md) - The key to the shared workshop: sign up, pick a username, turn on two-factor, public vs private.
- [T42: Conecte seu Computador ao GitHub](lessons/t42.md) - A chave para a porta: o GitHub CLI, seu nome e e-mail no git, chaves SSH, corrigindo 'Permission denied'.
- [T43: Seu Primeiro Repositório](lessons/t43.md) - De uma pasta no seu computador para o GitHub: .gitignore primeiro, um comando para publicar, segredos protegidos, um README.
- [T48: Seu Primeiro Site no GitHub Pages](lessons/t48.md) - Cinco passos de uma pasta vazia até um endereço web no ar: crie o repositório, envie uma página, ative o Pages, verifique-o, coloque o link na descrição.

## Fase 6: A Cozinha (Backend)

Servidores, APIs e bancos de dados

> Construindo a cozinha do restaurante que prepara a comida

- [T21: Servidor Node.js](lessons/t21.md) - Construindo a cozinha: servidor HTTP, servindo arquivos, tratando requisições.
- [T22: Endpoints de API](lessons/t22.md) - O cardápio: design REST, respostas JSON, roteamento.
- [T23: Banco JSON](lessons/t23.md) - O livro de receitas: ler/escrever arquivos, CRUD com JSON.
- [T24: SQLite](lessons/t24.md) - O arquivo suspenso: SQL, tabelas, CRUD, schema, chaves estrangeiras.
- [T25: Autenticação](lessons/t25.md) - A conferência de identidade: sessões, cookies, hashing de senha, login/logout.
- [T44: Colocando um Servidor Online](lessons/t44.md) - Sua cozinha precisa de um prédio: sua própria máquina com o Tailscale Funnel, uma pequena VPS com Caddy ou uma plataforma. Custos, concessões e o que muda em produção.
- [T45: Um Servidor Python com FastAPI](lessons/t45.md) - A mesma cozinha em Python: uv, rotas que retornam HTML e JSON, parâmetros tipados, testes com TestClient.
- [T46: HTML over the Wire com htmx](lessons/t46.md) - A cozinha envia pratos prontos: o servidor retorna pedaços de HTML, e o htmx os insere na página. Uma lista em FastAPI com adição e exclusão.

## Fase 7: O Chef Robô (IA)

Integrando inteligência artificial

> Contratando um robô que leu milhões de livros para ajudar na sua cozinha

- [T26: Ollama e Chat](lessons/t26.md) - O chef robô: setup de LLM local, API de chat, interface de chat.
- [T27: App Full Stack com IA](lessons/t27.md) - O restaurante inteiro: conectar frontend, backend, IA e banco.

## Fase 8: O Kit de Franquia (Frameworks Frontend)

UI baseada em componentes e JavaScript com tipagem segura

> Atualizando de um cardápio desenhado à mão para um sistema PDV profissional

- [T28: Fundamentos de React](lessons/t28.md) - Pensando em componentes: JSX, props, tratamento de eventos, renderização de listas.
- [T29: Estado e Efeitos no React](lessons/t29.md) - UIs interativas: useState para memória, useEffect para efeitos colaterais.
- [T30: TypeScript](lessons/t30.md) - Segurança de tipo: anotações, interfaces, tipando componentes React.
- [T31: Next.js: Roteamento e Renderização](lessons/t31.md) - Roteamento baseado em arquivos, server vs client components, layouts.
- [T32: Next.js: Dados e API](lessons/t32.md) - Busca de dados em server components, rotas de API, montando uma página completa.
- [T40: Case Study: Shipping kakkoi.dev](lessons/t40.md) - A real Next.js site in production: static export, two languages, GitHub Pages, a meta CSP, stale deploys.

## Fase 9: A Sede (Frameworks Backend)

Arquitetura backend de nível corporativo com Nest.js

> Construindo a cozinha corporativa que gerencia todas as filiais da franquia

- [T33: Nest.js: Arquitetura](lessons/t33.md) - Módulos, controllers, services e injeção de dependência.
- [T34: Nest.js: Dados e Autenticação](lessons/t34.md) - DTOs, validação, integração com banco, guards de autenticação.

## Fase 10: O Kit de Lego (Web Components)

Invente suas próprias tags HTML - componentes nativos da plataforma que funcionam em qualquer framework

> Peças de Lego embutidas no navegador. Encaixe-as, sem precisar de framework

- [T35: Web Components I](lessons/t35.md) - Invente suas próprias tags: Custom Elements, Shadow DOM, :host e ::part.
- [T36: Web Components II](lessons/t36.md) - Templates, slots, callbacks de ciclo de vida e o Lit como camada de açúcar.

## Fase 11: A Planta (Design de Sistemas)

Arquitete sistemas grandes: escala, armazenamento, cache, trade-offs

> Arquitetos desenham plantas antes que alguém derrame concreto

- [T37: Design de Sistemas: O Framework](lessons/t37.md) - Requisitos, entidades, API, design de alto nível, deep dives, trade-offs.
- [T38: Design de Sistemas: Escala e Armazenamento](lessons/t38.md) - Vertical vs horizontal, SQL vs NoSQL, replicação, sharding, teorema CAP.
- [T39: Design de Sistemas: Cache, Filas e Padrões](lessons/t39.md) - Cache-aside, filas, load balancers, CDNs, monolito vs microsserviços, números para saber.
