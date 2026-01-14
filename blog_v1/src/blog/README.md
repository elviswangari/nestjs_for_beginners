## 🧠 Understanding the Blog Module

When you generated the **blog module** using the NestJS CLI, you may have noticed a few new directories added to the project structure. These folders are important because they help organize how data flows through the application.

Let’s briefly explain them:

---

### 📨 `dto` – Data Transfer Objects

`dto` stands for **Data Transfer Object**.

This folder contains files that define **how data should look** when it is sent to or from the API. DTOs are commonly used to:

* validate incoming request data
* control which fields are allowed
* enforce types and structure

They usually work together with **class-validator decorators** such as:

* `@IsString()`
* `@IsNotEmpty()`
* `@IsEmail()`
* `@IsOptional()`

> In simple terms: DTOs protect your API from invalid or unexpected data.

---

### 🧩 `entities` – Database Models

The `entities` folder contains classes that represent **database tables or records**.

For example:

* a **Blog entity** may have:

    * id
    * title
    * content
    * author
    * timestamps

These are typically used with ORMs such as:

* TypeORM
* Prisma
* Sequelize

> Think of entities as the “shape” of your data inside the database.

---

As we continue building the blog module, we will:

* create DTOs for blog posts
* define entity models
* implement controllers and services
* connect them to the database

