# NextRay POC

Prontuário digital para psicólogos clínicos, com criptografia de conhecimento zero: o texto é cifrado no navegador com a senha mestra do profissional e o servidor guarda apenas o envelope ilegível (`v1.sal.iv.cifra`).

**URL pública:** https://nextraypoc.netlify.app · **Documentação:** `docs/adr/` (decisões de arquitetura)

## Como funciona
1. O psicólogo escreve as anotações e, se quiser, gera a evolução estruturada por IA (`/api/resumo`, com fallback Gemini, Groq e OpenAI). **O texto vai como digitado ao provedor de IA, sem sanitização: use apenas dados fictícios na POC.**
2. Define a senha mestra. O navegador cifra (PBKDF2-SHA256 + AES-256-GCM, `utils/cripto.ts`) e envia só o envelope (`/api/prontuarios`).
3. O servidor recusa texto em claro e grava o envelope no Supabase.
4. Para abrir, o navegador decifra com a senha. Sem a senha ninguém lê, nem a NextRay (não há recuperação).

## Rodar do zero
Requisitos: Node 22 e uma conta no Supabase.

```bash
git clone https://github.com/JOAAOST/nextray-poc.git && cd nextray-poc
npm install
cp .env.example .env.local      # Windows: copy .env.example .env.local
# preencha as chaves (veja a tabela abaixo)
npm run dev                     # http://localhost:3000
```

Banco: no **SQL Editor** do Supabase, execute `db/schema.sql` (cria a tabela `prontuarios` e libera o acesso ao `service_role`). Sem as variáveis do Supabase, o armazenamento usa memória (serve para testar, mas não persiste na Netlify).

| Variável | Para quê |
|---|---|
| `SUPABASE_URL` | Project URL, só o endereço base (`https://xxxx.supabase.co`) |
| `SUPABASE_SERVICE_KEY` | Secret key do Supabase. **Só no servidor, nunca com prefixo `NEXT_PUBLIC_`** |
| `GEMINI_API_KEY` | Provedor 1 de IA |
| `GROQ_API_KEY` | Provedor 2 (fallback) |
| `OPENAI_API_KEY` | Provedor 3 (fallback) |

A IA funciona com pelo menos uma das três chaves. Nenhuma chave vai para o repositório: `.env*` está no `.gitignore`.

## Deploy
A POC é publicada na **Netlify** a partir do repositório (build: `npm run build`). Cadastre as variáveis da tabela acima nas variáveis de ambiente do site, disponíveis para as funções, e nunca no código.

## Testes e CI
```bash
npm test          # 13 testes (criptografia, sanitização, rota de prontuários)
npm run test:ci   # com cobertura, como no GitHub Actions
```
O workflow `.github/workflows/main.yml` roda `npm ci` e `npm run test:ci` em todo push e pull request para `main` e `develop`.

## Fluxo de trabalho
A `main` não recebe código direto. Cada pessoa trabalha em uma branch, abre pull request para `develop` e só faz merge com o CI verde.

## Limites conhecidos
Sem login (a lista de envelopes é pública a quem tiver a URL), sem limite de requisições, e o texto enviado à IA não é sanitizado (`utils/sanitizar.ts` existe e tem testes, mas a rota não a usa). Veja o documento de arquitetura e o plano de sprints.
