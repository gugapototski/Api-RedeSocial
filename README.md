# Api-RedeSocial

![NestJS](https://img.shields.io/badge/NestJS-API-E0234E?logo=nestjs)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ready-4169E1?logo=postgresql&logoColor=white)

API para uma rede social simples, com usuarios, postagens e comentarios.

## Recursos

- Cadastro e gerenciamento de usuarios.
- Criacao e listagem de postagens.
- Comentarios vinculados a postagens.
- Persistencia com Prisma.
- Configuracao por variaveis de ambiente.

## Estrutura

```text
src/modules/User          modulo de usuarios
src/modules/Postagem      modulo de postagens
src/modules/Comentario    modulo de comentarios
prisma/                   schema e migrations
test/                     testes e2e
```

## Como rodar

```bash
npm install
cp .env.example .env
npx prisma migrate dev
npm run start:dev
```

## Ambiente

Use `.env.example` como base para criar `.env`.

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=public"
```
