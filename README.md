# Sistema de Login e Cadastro

Cadastro e login com NextAuth, senhas protegidas com hash bcrypt e dados em MongoDB via Prisma.

🔗 **[Ver aplicação no ar](https://loginnext-gabrielcodamos-projects.vercel.app)**

## Funcionalidades

- **Cadastro**: cria a conta com nome, e-mail e senha, e avisa quando o e-mail já está em uso.
- **Login com e-mail e senha**: a senha é comparada com o hash bcrypt salvo no banco.
- **Login com GitHub**: entrada com a conta do GitHub, via OAuth.
- **Sessão**: a página inicial muda conforme o usuário está autenticado ou não.
- **Avisos na tela**: mensagens de sucesso e de erro no cadastro e no login.

## Tecnologias

- [Next.js 14](https://nextjs.org/) (App Router) e [React 18](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [NextAuth](https://next-auth.js.org/) para autenticação, com sessão JWT
- [Prisma](https://www.prisma.io/) com [MongoDB](https://www.mongodb.com/)
- [bcrypt](https://www.npmjs.com/package/bcrypt) para o hash das senhas
- [Tailwind CSS](https://tailwindcss.com/) e [shadcn/ui](https://ui.shadcn.com/)

## Estrutura

- `app/(auth)/login` e `app/(auth)/register`: telas de login e cadastro.
- `app/api/users/route.ts`: API que cria o usuário e gera o hash da senha.
- `app/api/auth/[...nextauth]/route.ts`: rotas do NextAuth.
- `lib/auth.ts`: configuração do NextAuth, com os provedores de credenciais e GitHub.
- `lib/db.ts`: conexão do Prisma com o banco.
- `prisma/schema.prisma`: modelos `User` e `Account`.

## Como rodar localmente

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/GabrielCodamo/loginnext.git
   cd loginnext
   npm install
   ```

2. Crie o arquivo `.env` a partir do exemplo e preencha as variáveis:

   ```bash
   cp sample.env .env
   ```

   | Variável | Descrição |
   | --- | --- |
   | `DATABASE_URL` | URL de conexão do MongoDB, com o nome do banco |
   | `SECRET` | Texto aleatório usado para assinar a sessão |
   | `NEXTAUTH_URL` | Endereço da aplicação, como `http://localhost:3000` |
   | `GITHUB_ID` e `GITHUB_SECRET` | Credenciais do OAuth App do GitHub |

   No OAuth App, use `http://localhost:3000/api/auth/callback/github` como URL de retorno.

3. Crie as coleções e os índices no banco:

   ```bash
   npx prisma db push
   ```

4. Inicie o servidor de desenvolvimento e acesse [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

## Contato

**Gabriel Vieiralves**: [LinkedIn](https://www.linkedin.com/in/gabriel-vieiralves) · [GitHub](https://github.com/GabrielCodamo)
