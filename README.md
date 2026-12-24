# Blog-Api-NestJS

> Repositorio archivado. Lo conservo como referencia de lo que practiqué; ya no lo mantengo.

Práctica de NestJS con un CRUD de usuarios en memoria. Iba a ser la API de un blog, pero no llegué a hacer publicaciones ni comentarios. El CRUD con base de datos está en [NestjsCRUD](https://github.com/JeanCaicedo/NestjsCRUD).

![NestJS](https://img.shields.io/badge/NestJS%2011-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black)

## Estado del proyecto

Tiene el scaffolding del CLI de NestJS y un módulo de usuarios con endpoints CRUD (`GET`, `POST`, `PUT`, `DELETE`) cuyos datos viven en un array en memoria dentro del controller — aún no hay base de datos ni ORM conectados.

## Stack

- Framework: NestJS 11 (`@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`)
- Lenguaje: TypeScript 5.7
- Runtime: Node.js sobre Express
- Testing: Jest 30 + Supertest
- Tooling: ESLint 9, Prettier 3

## Requisitos previos

- Node.js >= 18
- npm

## Instalación

```bash
git clone https://github.com/JeanCaicedo/Blog-Api-NestJS.git
cd Blog-Api-NestJS
npm install
```

## Ejecución

```bash
# Desarrollo con recarga en caliente
npm run start:dev

# Producción
npm run build
npm run start:prod
```

Por defecto el servidor queda en `http://localhost:3000`.

## Scripts disponibles

| Script | Descripción |
| --- | --- |
| `start` | Arranca la aplicación |
| `start:dev` | Arranca en modo watch |
| `start:debug` | Arranca con `--debug --watch` |
| `start:prod` | Ejecuta el build compilado (`dist/main`) |
| `build` | Compila el proyecto con `nest build` |
| `format` | Aplica Prettier sobre `src/` y `test/` |
| `lint` | Corre ESLint con `--fix` |
| `test` | Ejecuta los tests unitarios con Jest |
| `test:watch` | Jest en modo watch |
| `test:cov` | Jest con cobertura |
| `test:e2e` | Ejecuta los tests end-to-end |

## Endpoints implementados

Recurso `users` (datos en memoria, interfaz `{ id, name, email }`):

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/users` | Lista todos los usuarios |
| GET | `/users/:id` | Obtiene un usuario por id (404 si no existe) |
| POST | `/users` | Crea un usuario (body `{ name, email }`) y asigna el id siguiente |
| PUT | `/users/:id` | Actualiza nombre y/o email de un usuario |
| DELETE | `/users/:id` | Elimina un usuario por id |

## Estructura del proyecto

```
src/
├── app.controller.ts
├── app.controller.spec.ts
├── app.service.ts
├── app.module.ts
├── main.ts
└── users/
    ├── users.controller.ts
    └── users.controller.spec.ts
test/                          # Tests e2e
```

## Autor

Jean Caicedo — [@JeanCaicedo](https://github.com/JeanCaicedo)
