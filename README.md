# Beginner Tutorial: Building a NestJS Application

## Introduction

This project is a beginner-friendly walkthrough of building a backend application using **NestJS**. It documents my learning journey as I explore a new JavaScript framework and strengthen my backend development skills.

This is **not** meant to be the most advanced or perfectly optimized NestJS application. Instead, it focuses on clarity and learning by doing. If you’re also new to NestJS, feel free to follow along as I gradually add more features and improve the codebase.

## Disclaimer

This project reflects my personal learning process. Some implementations may be simplified or non-idiomatic, but they work and are intentionally written for beginners to understand.

Contributions, suggestions, and corrections are welcome.

## Prerequisites

To get the most out of this tutorial, you should have:

* Basic understanding of **JavaScript**
* Familiarity with **Object-Oriented Programming (OOP)**
* Some exposure to **TypeScript** concepts (classes, interfaces, types)

If you are comfortable with these, you are ready to dive into NestJS.

## What is NestJS?

NestJS is a progressive **Node.js framework** built with TypeScript. It is designed for building efficient, scalable, and maintainable **server-side applications**, including:

* REST APIs
* Microservices
* Real-time applications
* GraphQL backends

It emphasizes modular architecture and clean structure, making it a great choice for learning backend concepts properly.

## Getting Started

### Install the NestJS CLI

NestJS provides a command-line interface (CLI) that helps generate projects, modules, services, and more.

Install it globally using your preferred package manager:

Using npm:

```bash
npm i -g @nestjs/cli
```

Using pnpm:

```bash
pnpm i -g @nestjs/cli
```

### Create a New Project

Run the following command:

```bash
nest new your-project-name
```

You will be prompted to choose a package manager (npm, pnpm, yarn, bun). Select your preferred option and NestJS will scaffold the project automatically.

After installation, move into the project directory and start the development server:

```bash
npm run start:dev
```
>note: nest initializes git by default to remove it by running ```rm -rf your-project-name/.git```
## Project Overview

In this tutorial, we will build a **simple blog API** using NestJS.

The project will be developed in stages. Each feature set will be created in a separate branch, and once complete, everything will be merged into the `main` branch.

### API Features

A typical blog platform includes:

1. **Authentication & Authorization**
2. **User management**

    * Authors
    * Readers
3. **Blog posts**
4. **Comments**
5. (More features coming soon…)

We will implement these step-by-step while learning core NestJS concepts such as:

* Modules
* Controllers
* Services
* Providers
* Dependency Injection
* Data Validation

## Follow the Journey

This repository will continue to evolve as I learn more.

⭐ Feel free to star the repo

🍴 Fork it and experiment

📝 Open issues or PRs with suggestions

