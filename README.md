# falafel

A small Symfony 4 practice project (2018) for managing books and libraries: Doctrine entities, form-based CRUD pages and image upload.

## Built on

The [Symfony 4](https://symfony.com) Flex skeleton (MIT) with `orm-pack`, Twig, Form and MakerBundle. The application code is in `src/Controller`, `src/Entity`, `src/Repository` and `templates/`.

## What it contains

- **Entities:** `Book` (name, price, image), `Library` (name, address, image) and a `library_book` join table class
- **Book pages** (`bookController`): list, show, create (with image upload to `web/uploads/brochures/`), edit and delete
- **Library pages** (`libraryController`): list, show, create, edit and delete
- **Templates:** Twig views for each page plus a shared navbar
- **Database:** `symphony.sql`, a MySQL dump with the `book`, `library` and `library_book` tables and sample rows

## Stack

PHP 7.1+, Symfony 4, Doctrine ORM, Twig, MySQL.

## Running locally

```bash
composer install
cp .env.dist .env      # set DATABASE_URL and a new APP_SECRET
# create the database and import symphony.sql
php -S localhost:8000 -t public
```

## Routes

| Path | Action |
|------|--------|
| `/` | List libraries |
| `/library/{id}`, `/new_library`, `/library/edit/{id}`, `/library/delete/{id}` | Show / create (with image upload) / edit / delete a library |
| `/book`, `/book/{id}` | List / show books |
| `/new_book`, `/book/edit/{id}`, `/book/delete/{id}` | Create / edit / delete a book |
