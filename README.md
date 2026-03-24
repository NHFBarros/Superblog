# Superblog

Um blog simples construído com **Next.js (App Router)** e **Prisma**, com funcionalidades de exibição de posts e autores.

---

## Tecnologias

- Next.js – Framework React moderno com App Router
- Prisma – ORM para acesso ao banco de dados
- TypeScript – Tipagem estática
- Banco de dados suportado pelo Prisma (PostgreSQL, MySQL, SQLite, etc.)
- TailwindCSS (opcional) – Estilização rápida

---

## Funcionalidades

- Listagem de posts
- Página de post individual com autor
- 404 caso o post não exista
- Estrutura de rotas dinâmicas (`app/posts/[id]`)

---

## Instalação

1. Clone o repositório:

git clone https://github.com/seu-usuario/superblog.git

cd superblog


2. Instale as dependências:

npm install

ou

yarn install


3. Configure o banco de dados no `.env`:

DATABASE_URL="postgresql://user:password@localhost:5432/superblog"


4. Rode as migrações do Prisma:

npx prisma migrate dev --name init


5. Inicie o servidor de desenvolvimento:

npm run dev

ou

yarn dev


Acesse em: `http://localhost:3000`

---

## Estrutura do Projeto


app/
posts/
[id]/page.tsx # Página de cada post
lib/
prisma.ts # Instância do PrismaClient
.env # Variáveis de ambiente


---

## Uso

- Acesse `/posts/{id}` para ver um post específico
- Se o `id` não existir, a página redireciona para 404
- Crie posts diretamente no banco ou futuramente via admin

---

## Contribuição

1. Faça um fork do projeto  
2. Crie sua branch (`git checkout -b feature/nova-funcionalidade`)  
3. Commit suas alterações (`git commit -m 'Add nova funcionalidade'`)  
4. Push para a branch (`git push origin feature/nova-funcionalidade`)  
5. Abra um Pull Request  

---

## Licença

MIT License © 2026 Nickolas Henrique# Superblog
