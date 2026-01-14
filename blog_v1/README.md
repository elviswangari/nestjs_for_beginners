## 🧭 Understanding the Project Structure

### 📁 Default NestJS Project Structure

```
nest_for_beginners/
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   └── main.ts
├── test/
│   └── app.e2e-spec.ts
├── package.json
├── tsconfig.json
├── tsconfig.build.json
└── nest-cli.json
```

The structure above is what NestJS generates by default when you create a new project.

---

## 🗂️ What Each File Does

* **`nest-cli.json`** – configuration file used by the NestJS CLI to understand your project layout
* **`package.json`** – contains project metadata, dependencies, scripts, and package versions
* **`tsconfig.json`** – main TypeScript configuration file (compiler options, paths, strict mode, etc.)
* **`tsconfig.build.json`** – TypeScript configuration specifically used during the build process
* **`src/`** – where your actual application code lives (modules, controllers, services, etc.)
* **`test/`** – contains end-to-end and unit tests

---

## 📌 Inside the `src` Directory

The `src` folder is the heart of your NestJS project. This is where you write backend logic such as controllers, services, modules, and more.

Let’s break down the key files:

* **`main.ts`**
  Entry point of the application. It bootstraps the NestJS app and starts the HTTP server using `NestFactory.create()`.

* **`app.module.ts`**
  The root module that brings all other modules together.

* **`app.controller.ts`**
  Handles incoming HTTP requests and defines route handlers.

* **`app.service.ts`**
  Contains business logic used by the controller.

> NestJS follows a **modular architecture** and embraces the **MVC-style pattern** where controllers handle requests and services handle logic.

---

## ⚙️ Platforms (Express vs Fastify)

NestJS supports multiple HTTP platforms. By default, it uses **Express**, but you can optionally switch to **Fastify** for better performance.

Both are supported via Nest adapters.

---

## ▶️ Starting the Application

Before starting the app, install the project dependencies:

Using pnpm:

```bash
pnpm install
```

Using npm:

```bash
npm install
```

Then start the development server:

Using pnpm:

```bash
pnpm run start:dev
```

Using npm:

```bash
npm run start:dev
```

Your NestJS application will now be running in watch mode and changes will restart the server automatically.

---

## 🗄️ Setting Up the Database

In this application we will use:

* **PostgreSQL** as the database
* **Prisma** as the ORM (Object-Relational Mapper)

Prisma is an open-source ORM for Node.js and TypeScript that lets you work with the database using **auto-generated TypeScript clients**, instead of writing raw SQL manually.

---

### 🧩 Step 1 — Install Prisma

First, install Prisma CLI (as a dev dependency):

Using npm:

```bash
npm install --save-dev prisma
```

Using pnpm:

```bash
pnpm install --save-dev prisma
```

Then install the **Prisma Client** (runtime dependency used inside your app):

```bash
npm install @prisma/client
```

or

```bash
pnpm install @prisma/client
```

> Prisma CLI is for **development**
> Prisma Client is used **inside your NestJS code**

---

### 🚀 Step 2 — Initialize Prisma in the Project

Run the Prisma init command:

```bash
npx prisma init
```

This will automatically create:

* a new `prisma/` directory
* a `schema.prisma` file
* an `.env` file containing your database connection variable

---

### 📝 Step 3 — Configure the Prisma Schema

Open:

```
prisma/schema.prisma
```

By default, Prisma 7 uses **ES modules**, while most NestJS projects use **CommonJS**. To ensure compatibility, update the **generator block** like this:

```prisma
generator client {
  provider     = "prisma-client-js"
  output       = "../src/prisma/generated/prisma"
  moduleFormat = "cjs"
}

datasource db {
  provider = "postgresql"
}
```

What this does:

* `provider` — tells Prisma to generate a TypeScript client
* `output` — where the generated client will live
* `moduleFormat` — ensures compatibility with NestJS (uses CommonJS)
* `datasource` — sets PostgreSQL as the database provider

---

### 🔐 Step 4 — Add Your Database URL

In the generated `.env` file, set your connection string:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=public"
```

Replace:

* `USER` – your PostgreSQL username
* `PASSWORD` – your PostgreSQL password
* `HOST` – usually `localhost`
* `PORT` – default is `5432`
* `DATABASE` – the database name you created

---

[//]: # ()
[//]: # (### 🛠️ Step 5 — Create the Database Tables &#40;Coming Soon&#41;)

[//]: # ()
[//]: # (Next, we will:)

[//]: # ()
[//]: # (* define models inside `schema.prisma`)

[//]: # (* run migrations)

[//]: # (* generate the Prisma client)

[//]: # (* connect it in NestJS services)

### setting up prisma to connect
well need to create a prisma service and module since we will be reusing the prisma instance. so go ahead and run the following command

```bash
nest g resource prisma --no-spec
```
you can delete the prisma controller file since we don't need it and because we are reusing the prisma service ensure the prisma module file looks like this

`prisma.module.ts`
```ts
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}

```

then run the following command to generate the prisma client instance

```bash
npx prisma generate
```
---

now we can use the instance that is generated inside the prisma service file
>not the prisma client was generated inside the src/prisma

now we extend the prisma service from prisma client that implements on init and on destroy 
 great now we can get into blog creation

`prisma.service.ts`
```ts
import {Injectable, OnModuleDestroy, OnModuleInit,} from '@nestjs/common';
import {PrismaClient} from "./generated/prisma/client";

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy{
    async onModuleInit(){
        await this.$connect();
    }
    async onModuleDestroy(){
        await this.$disconnect();
    }
}


```

## 📝 Blog Application

Since we are building a **blog application**, we will start by creating modules to organize the different features of the project.

Earlier, we identified the main parts of a typical blog system. These will guide how we structure the application:

1. **Blog posts** – create, read, update, and delete posts
2. **Users** – readers and authors who interact with the platform
3. **Comments** – users commenting on blog posts
4. **Authentication & Authorization** – login, registration, and access control
5. **More features** – to be added as the project grows

Each of these will eventually become its own **NestJS module**, helping us keep the codebase clean, modular, and easy to maintain.

---

## 🧩 Blog Posts Module

Let’s start with the **Blog Posts module**.

There are two main ways to create it:

### ✅ Option 1: Manually create folders and files

You could:

* create a `blog` directory
* add:

    * `blog.module.ts`
    * `blog.controller.ts`
    * `blog.service.ts`
* then manually register the module in `app.module.ts`

This works, but it is easy to forget imports or misconfigure files.

---

### 🚀 Option 2 (Recommended): Use the NestJS CLI

The easier and cleaner approach is to let the CLI generate everything for you.

Run:

```bash
nest generate resource blog
```

This will automatically:

* create the **blog directory**
* generate:

    * module
    * controller
    * service
    * DTOs
* optionally CRUD boilerplate
* register the module in `app.module.ts` for you

> Notice we use **singular** `blog` instead of `blogs`.
> NestJS best practice is to name resources in **singular form**.

---

### ⏩ Shorthand version

You can also use the short form:

```bash
nest g res blog
```

---

### 🧪 Skipping Test Files

If you don’t want the `.spec.ts` test files created, run:

```bash
nest g res blog --no-spec
```

This is helpful for beginners who want to focus on building features first before learning testing.

> **Note**
> When prompted by the CLI:
>
> * choose **REST API** as the transport layer
> * choose whether you want **CRUD boilerplate code** generated automatically (Yes/No based on preference)

---

## 🧭 Understanding the Modules

As the project grows, each major feature will live in its own module. The table below lists the modules and where to find their detailed documentation.

| Module    | Documentation      | Description                                       |
|-----------|--------------------|---------------------------------------------------|
| **Blog**  | `./blog/README.md` | Handles blog posts (create, read, update, delete) |
| **Users** | `./user/README.md` | Manages users, authors, and readers               |

More modules will be added as we continue building the application, such as authentication and comments.
