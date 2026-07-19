# Ideal ERP

ERP simples ligado ao Supabase, com cadastro de clientes, orçamentos que viram
ordens de serviço após aprovação, acompanhamento de execução, financeiro com
dashboard e controle de acesso por aba/funcionário.

## Já está pronto no Supabase

O projeto **alissonfreitas821-max's Project** (`jaxrkzfcyfhtcxyzsuvw`) já tem:

- Tabelas: `empresa`, `usuarios`, `clientes`, `orcamentos`, `ordens_servico`, `transacoes`
- Row Level Security habilitado em todas as tabelas
- Códigos de acesso dos usuários guardados como **hash** (nunca em texto puro),
  validados por uma função no banco (`verificar_login`)
- 4 usuários de exemplo já criados:

| Perfil | Código |
|---|---|
| Administrador | `0000` |
| Orçamentista (Comercial) | `1234` |
| Técnico de Campo | `2345` |
| Financeiro | `3456` |

**Troque esses códigos assim que possível** pela própria aba "Usuários" dentro
do sistema (botão "Novo código").

## Rodando localmente

```bash
npm install
cp .env.example .env   # já vem preenchido com as credenciais do seu projeto
npm run dev
```

Abra o endereço que o Vite mostrar no terminal (geralmente `http://localhost:5173`).

## Publicando (para acessar de qualquer lugar / celular)

A forma mais simples é o [Vercel](https://vercel.com) ou [Netlify](https://netlify.com):

1. Suba esta pasta num repositório (GitHub, por exemplo).
2. Importe o repositório no Vercel/Netlify.
3. Configure as variáveis de ambiente `VITE_SUPABASE_URL` e
   `VITE_SUPABASE_ANON_KEY` (valores em `.env.example`).
4. Deploy. Pronto — o painel fica acessível por um link, para toda a equipe.

## Sobre a chave usada no código

A chave em `src/lib/supabaseClient.js` é a **anon/publishable key** — ela é
pública por natureza (roda no navegador de cada usuário) e a segurança real
fica nas regras de RLS e nas funções do banco. **Nunca** coloque a
`service_role key` neste projeto: essa é secreta e daria acesso total,
ignorando as regras de segurança.

## Limitação atual de segurança (importante)

Hoje, as tabelas de negócio (`clientes`, `orcamentos`, `ordens_servico`,
`transacoes`, `empresa`) estão liberadas para qualquer pessoa que tenha a
anon key (ou seja, qualquer um com o link do app). Isso é adequado para uso
interno controlado, mas **não impede alguém de acessar os dados direto pela
API do Supabase, fora do app**. Se quiser reforçar isso mais adiante, dá para
evoluir para autenticação real do Supabase (e-mail/senha ou magic link) com
políticas de RLS por usuário — posso te ajudar a implementar quando quiser.
