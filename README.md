# ⚡ TechMemory - Sistema de Estudos na Nuvem

Sistema completo de gerenciamento de estudos com sincronização na nuvem via Supabase (Postgres + Auth).

## 🚀 Funcionalidades

- 📝 **Anotações** - Crie, edite e proteja suas notas
- ✅ **Tarefas** - Gerencie suas tarefas com prioridades
- 🚀 **Projetos** - Organize seus projetos
- 🔖 **Bookmarks** - Salve sites importantes
- 💡 **Ideias de Estudo** - Registre suas ideias
- 🔒 **Cofre Pessoal** - Proteja informações sensíveis com senha
- 🏷️ **Etiquetas** - Organize com tags
- 🔍 **Busca Global** - Encontre qualquer coisa rapidamente
- 📈 **Estatísticas** - Acompanhe seu progresso

## 📋 Pré-requisitos

- [Supabase Account](https://app.supabase.com)
- [GitHub Account](https://github.com)
- [Netlify Account](https://app.netlify.com) (para deploy)

## 🔧 Configuração do Supabase

1. Acesse https://app.supabase.com e crie um novo projeto.
2. Abra `Settings` → `API` e copie a `URL` e a `anon` (Public) `API Key`.
3. No SQL Editor do Supabase execute o arquivo `sql/create_tables.sql` incluído neste projeto para criar as tabelas.
4. No Netlify (ou outro host), defina as variáveis de ambiente `SUPABASE_URL`, `SUPABASE_ANON_KEY` e (opcional) `SUPABASE_USER_ID`.

OBS: Esta versão do app armazena todos os dados no Supabase; não existe fallback automático para armazenamento local. Para separar dados por utilizador, defina `SUPABASE_USER_ID` ou integre o Supabase Auth.

## 📁 Estrutura do Projeto

```
memory/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos
├── js/
│   ├── supabase-config.js  # Configuração Supabase
│   └── app.js          # Lógica da aplicação
├── sql/
│   └── create_tables.sql # Schema SQL para executar no Supabase
├── .gitignore
└── README.md
```

## 🚀 Deploy

### GitHub + Netlify

1. Crie um repositório no GitHub
2. Faça push do código:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/SEU-USER/techmemory.git
git push -u origin main
3. Acesse o Netlify
4. Clique em "New site from Git"
5. Selecione o repositório GitHub
6. Configure:
   - Build command: (deixe vazio)
   - Publish directory: . ou /
7. Clique em "Deploy site"

### Netlify config

- Arquivo de configuração adicionado: [netlify.toml](netlify.toml)
  - Publica a raiz do repositório (`publish = "."`).
  - Redireciona todas as rotas para `index.html` para suportar SPA.

### Próximos passos

- Faça push para o repositório GitHub e conecte no Netlify (New site from Git).
- Se quiser deploy via CLI, instale a Netlify CLI e rode:

```bash
npm install -g netlify-cli
netlify deploy --prod --dir=.
```

## 📱 Uso no Telemóvel

O app é totalmente responsivo e funciona bem em dispositivos móveis. Para uma experiência nativa:

1. Abra o site no navegador do telemóvel
2. No Chrome: toque nos 3 pontinhos > "Adicionar à tela inicial"
3. No Safari (iOS): toque no ícone de compartilhar > "Adicionar à Tela de Início"

## 🔐 Segurança

- Autenticação e regras podem ser geridas pelo Supabase Auth (opcional).
- Cada registro possui `user_id` — defina `SUPABASE_USER_ID` para separar dados por utilizador ou integre Supabase Auth.
- O Cofre usa criptografia XOR com senha do usuário localmente antes de enviar para o servidor.

## ☁️ Deploy no Netlify — Passo a passo e variáveis de ambiente

Siga estes passos para garantir que o site e as Netlify Functions funcionem corretamente.

1. No painel do Netlify (Site settings → Build & deploy → Environment), adicione as variáveis abaixo:
  - `SUPABASE_URL` — URL do seu projeto Supabase (ex: https://xyz.supabase.co)
  - `SUPABASE_ANON_KEY` — Chave pública (anon) do Supabase
  - `SUPABASE_USER_ID` — (opcional) id a usar como `user_id` por padrão
  - `OPENAI_API_KEY` — Chave da OpenAI (se for usar geração de letras via OpenAI)
  - `ANTHROPIC_API_KEY` — (opcional) chave Anthropic/Claude
  - `QWEN_API_KEY` — (opcional) chave Qwen
  - `DEFAULT_LYRICS_PROVIDER` — (opcional) `openai` | `claude` | `qwen` para forçar provider

2. Confirme que o `netlify.toml` contém `functions = "netlify/functions"` (já configurado neste repositório).

3. Execute o SQL de schema no Supabase:
  - Acesse o SQL Editor do Supabase e cole `sql/create_tables.sql`.
  - Isso criará tabelas como `notes`, `lyrics` e `api_keys`.

4. Deploy no Netlify:
  - Push do código para o GitHub e conecte o repositório ao Netlify (ou use deploy manual).
  - Publish directory: `.` (raiz). Build command: deixe vazio para site estático.

5. Testes pós-deploy (valide rapidamente):
  - Abra o site público.
  - Abra DevTools → Network.
  - Na app, vá a **API Keys** e salve uma chave de teste (use uma senha local para encriptação).
  - Clique em **🤖 Gerar letra completa (IA)** — verifique que a requisição vai para `/.netlify/functions/generate-lyric` e retorna `{ text }`.
  - Se ocorrer erro 500, verifique os logs das Functions no painel do Netlify para detalhes.

6. Dicas de segurança:
  - Sempre prefira colocar chaves secretas no painel do Netlify (variáveis de ambiente). Não deixe `OPENAI_API_KEY` no código cliente.
  - A secção **API Keys** do app armazena valores encriptados com uma senha local (AES-GCM); a senha de desencriptação nunca é enviada ao servidor.

## Nota sobre a UI

- O item de menu `🔐 Proteger Itens (Seleção)` foi removido (não é mais exibido).

Se quiser, atualizo o `README.md` com screenshots rápidos de onde definir as Variáveis de Ambiente no Netlify ou adiciono um pequeno script `deploy.sh` para automatizar commits e deploy via Netlify CLI.

## 🛠️ Tecnologias

- HTML5 / CSS3 / JavaScript Vanilla
- Firebase Authentication
- Cloud Firestore
- Design responsivo (Mobile First)
 - HTML5 / CSS3 / JavaScript Vanilla
 - Supabase (Postgres + Auth)
 - Design responsivo (Mobile First)

## 🔁 Migração para Supabase

Se o Firebase está a complicar, pode usar o Supabase como alternativa (Postgres + Auth).

- Crie um projeto no https://app.supabase.com
- Abra o menu `Settings` → `API` e copie a `URL` e a `anon` (Public) `API Key`.
- No Supabase, abra o SQL Editor e cole o conteúdo de `sql/create_tables.sql` para criar as tabelas (ou rode via psql).

Adicione o cliente Supabase no frontend:

1. Instale o cliente:

```bash
npm install @supabase/supabase-js
```

2. Crie o arquivo `js/supabase-config.js` (já incluído no projeto) e substitua `SUPABASE_URL` e `SUPABASE_ANON_KEY` pelas suas chaves.

3. Exemplos rápidos de uso no `js/app.js`:

```javascript
import { supabase, fetchMemories, insertMemory } from './js/supabase-config.js';

// buscar memórias
const { data, error } = await fetchMemories();

// inserir
await insertMemory({ title: 'Exemplo', content: 'Conteúdo', user_id: null });
```

4. Segurança / Deploy:
  - Para produção, não deixe chaves embutidas no código público. Use variáveis de ambiente no Netlify ou outro host.
  - No Netlify: `Site settings` → `Build & deploy` → `Environment` → Adicione `SUPABASE_URL` e `SUPABASE_ANON_KEY`.

 Se quiser, eu posso também atualizar `js/app.js` para integrar chamadas com Supabase (criar, listar, editar, apagar). Diga-me quais funcionalidades quer migrar primeiro.

## ✨ Integração com IA para gerar letras

O app pode gerar letras automaticamente usando uma API externa (por exemplo OpenAI). Para ativar:

- `OPENAI_API_KEY`: adicione esta chave como variável pública no host (ou defina `window.OPENAI_API_KEY` durante testes). O app chamará a API de Chat Completions e preencherá a textarea com a letra gerada.
- Alternativa: `LYRICS_API_URL` e `LYRICS_API_KEY` — um endpoint customizado que aceite POST JSON com `{ title, theme, instructions, lang }` e retorne `{ text: '...' }`.

Exemplo seguro (recomendado): criar uma Netlify Function que use `OPENAI_API_KEY` no servidor e exponha um endpoint `/.netlify/functions/generate-lyric`.

1. Crie o ficheiro `netlify/functions/generate-lyric.js` (exemplo incluído no repositório).
2. Defina `OPENAI_API_KEY` nas variáveis de ambiente do Netlify (Site Settings → Build & deploy → Environment).
3. Configure `LYRICS_API_URL` no frontend apontando para `/.netlify/functions/generate-lyric`.

No repositório já existe um exemplo: `netlify/functions/generate-lyric.js`. Faça deploy e descubra o URL.

Cuidados:
- Não exponha chaves sensíveis em código público. Use um proxy/funcão serverless para proteger chaves em produção.
