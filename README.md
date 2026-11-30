# pokeverse
Pokeverse é um projeto de uma comunidade/fraternidade universitária web voltada para fãs de Pokémon que desejam se conectar, compartilhar paixões e aprender juntos. Participando de encontros marcados na página

## Funcionalidades
- Cadastro (nome de usuário, e-mail e senha) e login com nome de usuário **ou** e-mail
- Contador de membros e de posts vindo do banco
- Feed com filtro por categoria (Jogos, Animes, Trading Cards, Assuntos Gerais), cada uma com visual próprio:
  - **Jogos:** tela de Game Boy e posts como caixas de diálogo de RPG
  - **Animes:** linhas de velocidade, retícula de mangá e posts como quadros de mangá
  - **Trading Cards:** posts como cartas (moldura amarela, curtidas viram HP, brilho holográfico)
  - **Assuntos Gerais:** visual de Pokédex, com cada post numerado como uma entrada (Nº 0012)
- Laterais do feed (telas grandes) com destaques mais curtidos, treinadores mais ativos, próximos encontros
  ligados à categoria e status da categoria, cada uma com o visual do tema (`public/feed-laterais.js`)
- Criar posts com texto e/ou imagem, curtir/descurtir, comentar e apagar os próprios posts
- Feed avisa quando chegam posts novos (confere a cada 20 s)
- Seção de lançamento (30 de novembro de 2026) com atalho para o feed
- **Encontros presenciais** (`encontros.html`): marcar batalhas, trocas de cartas, torneios, maratonas e bate-papos,
  com data, local, cidade e vagas; confirmar presença ("Eu vou!"); filtros por tipo e cidade; aba "Que eu vou";
  os 3 próximos aparecem na página inicial. O local exato só aparece para quem tem conta.

## Segurança
- Senhas com bcrypt e sessão com JWT (`JWT_SECRET` gerado pelo Render)
- Limite de tentativas: login, cadastro, posts, curtidas e comentários (`server/limites.js`)
- Cabeçalhos de segurança com helmet (CSP, anti-clickjacking, nosniff)
- Imagens: só JPG, PNG ou WEBP de até 1,5 MB, conferindo o conteúdo do arquivo
- Consultas SQL parametrizadas e textos dos usuários exibidos sempre como texto (sem HTML)

## Tecnologias
- **Front-end:** HTML, CSS e JavaScript puro (`public/`)
- **Back-end:** Node.js + Express (`server/`)
- **Banco:** PostgreSQL (tabelas em `server/schema.sql`, criadas automaticamente ao iniciar)
- **Senhas:** bcrypt · **Sessão:** JWT

## Estrutura
```
public/            site (index.html, feed.html, encontros.html, style.css, app.js, script.js, feed.js, feed-laterais.js, encontros.js)
server/index.js    servidor Express (serve o site e a API)
server/db.js       conexão com o PostgreSQL
server/auth.js     geração/validação do token de login
server/limites.js  limites de tentativas por IP/usuário
server/routes/     rotas da API (auth.js, posts.js, encontros.js)
server/schema.sql  tabelas: usuarios, posts, curtidas, comentarios, encontros, encontro_participantes
render.yaml        configuração de deploy no Render
```

## Rodando localmente
1. Instale o [Node.js](https://nodejs.org) 20+ e o PostgreSQL (o instalador já inclui o pgAdmin).
2. No **pgAdmin**: clique com o botão direito em *Databases → Create → Database…*, nome `pokeverse`.
   Na aba *Definition*, deixe **Encoding = UTF8** (senão acentos dão erro).
3. Copie `.env.example` para `.env` e coloque a senha do seu Postgres na `DATABASE_URL`.
4. No terminal, na pasta do projeto:
   ```bash
   npm install
   npm run dev
   ```
5. Acesse http://localhost:3000. As tabelas são criadas sozinhas na primeira execução.

> O site precisa do servidor rodando. Abrir o `index.html` direto no navegador não carrega login nem posts.

## Deploy no Render
1. Envie o código para o GitHub.
2. No [Render](https://dashboard.render.com): **New → Blueprint** e selecione o repositório.
   O `render.yaml` cria o site (`pokeverse`) e o banco (`pokeverse-db`), já conectados, e gera o `JWT_SECRET`.
3. Clique em **Apply** e aguarde o deploy. A URL aparece no serviço `pokeverse` (ex.: `https://pokeverse.onrender.com`).

Observações do plano gratuito:
- O site "dorme" após ~15 min sem acesso; o primeiro acesso depois disso demora uns 30–50 s.
- O PostgreSQL gratuito do Render tem prazo de validade. Confira a data no painel do banco.

## Acessando o banco do Render pelo pgAdmin
1. No Render, abra o banco `pokeverse-db` → **Connect** → aba **External** e copie os dados.
2. No pgAdmin: *Servers → Register → Server…*
   - **General → Name:** `Pokeverse (Render)`
   - **Connection → Host:** o host externo (ex.: `dpg-xxxxx-a.oregon-postgres.render.com`)
   - **Port:** `5432` · **Maintenance database:** `pokeverse`
   - **Username / Password:** os do Render
   - **Parameters → SSL mode:** `require`
3. As tabelas ficam em *pokeverse → Schemas → public → Tables*.

## API
| Método | Rota | Login? | Descrição |
|---|---|---|---|
| POST | `/api/auth/cadastro` | | `{ nome_usuario, email, senha }` |
| POST | `/api/auth/login` | | `{ login, senha }` (login = usuário ou e-mail) |
| GET | `/api/auth/eu` | ✔ | dados do usuário logado |
| GET | `/api/estatisticas` | | `{ membros, posts }` |
| GET | `/api/posts?categoria=&depois=` | | lista posts (categoria opcional; `depois` = só ids maiores) |
| POST | `/api/posts` | ✔ | `{ categoria, conteudo, imagem }` (imagem opcional, data URL) |
| GET | `/api/posts/:id/imagem` | | imagem do post |
| DELETE | `/api/posts/:id` | ✔ | apaga (só o autor) |
| POST | `/api/posts/:id/curtir` | ✔ | curte/descurte |
| GET | `/api/posts/:id/comentarios` | | lista comentários |
| POST | `/api/posts/:id/comentarios` | ✔ | `{ conteudo }` |
| GET | `/api/encontros?tipo=&cidade=&meus=1&limite=` | | próximos encontros (`meus=1` exige login) |
| POST | `/api/encontros` | ✔ | `{ tipo, titulo, data_hora, local, cidade, vagas, descricao }` |
| DELETE | `/api/encontros/:id` | ✔ | cancela (só o organizador) |
| POST | `/api/encontros/:id/participar` | ✔ | confirma ou desfaz a presença |

Rotas com login exigem o header `Authorization: Bearer <token>`.

## Lançamento (pré-cadastro → site completo)

O site tem duas telas que se alternam sozinhas pela data da variável de ambiente `LAUNCH_AT`
(formato UTC, ex.: `2026-11-30T03:00:00.000Z` = 00:00 de 30/11 no horário de Brasília):

- **Antes da data:** qualquer endereço do site mostra o pré-cadastro (`public/pre-cadastro.html`).
  As rotas de posts, encontros e criação direta de conta ficam bloqueadas (HTTP 403).
- **Depois da data:** o site completo (`public/index.html`) assume e os convites por e-mail
  são enviados aos pré-cadastrados.
- **Sem `LAUNCH_AT` (ou com data inválida):** o site fica em modo pré-cadastro.

Para testar o site completo localmente, use uma data passada, por exemplo
`LAUNCH_AT=2020-01-01T00:00:00.000Z` no `.env`.
