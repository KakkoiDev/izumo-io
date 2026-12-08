# A Bancada

## Parte 1: Trabalhando com o Pi

O que é a bancada, como pedir e como ler o que o Pi fez

> Conhecer seu novo aprendiz antes de entregar as chaves

- [W01: O que é o Workbench (e os Três Riscos da IA)](lessons/w01.md) - O Pi Workbench é uma oficina local onde um agente de IA constrói seu aplicativo e um verificador observa cada movimento. O que ele faz, o que ele não faz e as três regras que mantêm você seguro.
- [W02: Pedindo Bem: Solicitações, Contexto e a Memória do Pi](lessons/w02.md) - Uma solicitação é uma ordem de serviço. Diga o que você quer e como saberá que funcionou, aponte o Pi para os arquivos certos e mantenha instruções permanentes em AGENTS.md.
- [W03: Lendo o que o Pi Fez](lessons/w03.md) - O caderno do contramestre: o arquivo de tarefas, um teste que falha e depois passa, o que 'verificado' significa, o commit que o harness faz e como voltar atrás.

## Parte 2: Seu Primeiro App

A pilha do servidor, uma peça por vez: páginas, visual, htmx, dados, regras, dois idiomas

> Conhecer cada cômodo da casa que você está construindo

- [W04: Your First App from the Starter](lessons/w04.md) - Pi never starts from nothing: the starter is a small, working notes app with tests. Make your copy, run it, and learn what each folder is for.
- [W05: Pages: HTML in Templates](lessons/w05.md) - A template is a form letter with blanks. Jinja fills the blanks, base.html is the shared frame, pages are whole pages and fragments are pieces. Add your first page.
- [W06: Looking Good: Basecoat and Tailwind](lessons/w06.md) - Furniture and floor plan: Basecoat gives ready-made components as class names, Tailwind arranges them. The classes that are almost always right, and the build step behind them.
- [W07: HTML over the Wire: htmx](lessons/w07.md) - A cozinha envia pratos prontos: o servidor retorna fragmentos HTML e o htmx 4 os coloca no lugar. Leia os fluxos de adição, exclusão e erros do projeto inicial, e as regras do htmx 4 que o Pi deve seguir.
- [W08: Dados que Permanecem: SQLite e Migrations](lessons/w08.md) - Um único arquivo guarda todos os dados do seu app. As migrations são os planos de reforma numerados que alteram o formato do banco de forma segura, e o db.py é a única porta de entrada.
- [W09: Regras como Funções Pequenas, Tipadas e Testadas](lessons/w09.md) - Mantenha as regras do app em funções puras: dados entram, dados saem, sem surpresas. Os tipos permitem que o pyright pegue erros antes que qualquer coisa rode, e testes pequenos verificam cada regra por completo.
- [W10: Two Languages: English and Japanese](lessons/w10.md) - Every word on the page goes through t("key"), with one dictionary per language. How the language is chosen, how to add a word, and why the starter's test keeps both dictionaries in step.

## Parte 3: Compartilhando

Histórico, GitHub, o celular, apps sem servidor e colocar no ar

> Abrir a porta para outras pessoas entrarem

- [W11: Git, the Time Machine the Harness Drives](lessons/w11.md) - Git records every verified change as a snapshot. Set it up once, read the history, see exactly what changed, go back, and try ideas on a branch.
- [W12: GitHub: Account, Connect, First Repository](lessons/w12.md) - Put a copy of your project's history on GitHub: a free account, your computer connected with gh, one command to publish, and the push you do after Pi's commits.
- [W13: No Celular: um Aplicativo Instalável (PWA)](lessons/w13.md) - Seu app já é um PWA: um manifest, um service worker, um ícone. Abra-o no seu celular via HTTPS, adicione-o à tela inicial e saiba o que funciona offline.
- [W14: Um Aplicativo Sem Servidor Algum](lessons/w14.md) - Uma pergunta decide se o seu app precisa de um servidor. Se não, ele roda inteiramente no navegador: de graça no GitHub Pages, funciona offline, sem nada para manter ligado. O que você ganha, o que você perde e como as pessoas ainda podem compartilhar ao vivo.
- [W15: Aplicativos Nativos para Celular sem Loja](lessons/w15.md) - Quando um PWA não é suficiente: o Capacitor encapsula o mesmo aplicativo em um invólucro nativo. Instalando no Android (um APK, releases do GitHub, a nova verificação do Google) e no iPhone (o que a Apple permite, dito claramente).
- [W16: Colocando no Ar](lessons/w16.md) - Três maneiras, uma para cada tipo de aplicativo: GitHub Pages para apps sem servidor, Tailscale Funnel como o padrão gratuito para apps com servidor, Fly.io para quando ele precisa ficar sempre ligado.

## Parte 4: Fazendo Crescer

Contas, IA dentro do app, encontrar bugs e entregar de verdade

> A casa está de pé. Agora você mora nela, conserta e aumenta

- [W17: Logins e Contas](lessons/w17.md) - Quem é você e o que você pode fazer? Quando um aplicativo precisa de contas, o login mais seguro que você já tem e as regras para criar um: senhas com hash, sessões, CSRF, HTTPS.
- [W18: Um Aplicativo que Usa IA](lessons/w18.md) - Seu computador já executa um modelo para o Pi. Seu aplicativo também pode consultá-lo: uma função tipada no shell, lógica pura ao redor dela, um teste que nunca chama o modelo real e os riscos da IA, agora para os seus usuários.
- [W19: Encontrando Bugs com o Pi: Reproduza Primeiro](lessons/w19.md) - Um médico examina antes de prescrever. Relate um bug com suas condições, faça o Pi vê-lo falhar antes de corrigi-lo, e deixe um teste falhando provar a causa. Uma história real do próprio harness.
- [W20: Shipping, and What Comes Next](lessons/w20.md) - Finishing is a skill: a shipping checklist for your app, keeping it simple so it still runs in two years, and where to go from here.
