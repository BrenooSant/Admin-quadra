# Admin das quadras

Painel web que cadastra e edita as quadras mostradas no [app de quadras](https://github.com/BrenooSant/My-app). Os dois usam o mesmo banco no Supabase.

- Login, com rotas protegidas
- Lista das quadras cadastradas
- Cadastro e edição de nome, endereço, preço e imagem

**Stack:** React 19, TypeScript, Vite e Supabase.

## Rodar

```bash
npm install
npm run dev
```

Crie um `.env` com as chaves do projeto no Supabase. Os nomes das variáveis estão em `src/lib/supabase.ts`.
