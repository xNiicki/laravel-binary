# Contributing to Laravel Binary

Thank you for considering contributing to Laravel Binary! Pull requests are welcome.

## The rules

1. **Keep it binary.** Routes, views, layouts, stylesheets, tables, seeders and tests are `.bin` files containing `0`, `1` and whitespace. A pull request containing human-readable application code will be closed with a polite `01101110 01101111`.
2. **`./01tisan lint` must pass.** It fails on any file that a human could read.
3. **`./01tisan test` must pass.** Add a test for what you changed. Tests are binary too.
4. **Hardcore Mode is preferred. Noob Mode is tolerated.** Nobody can tell the difference from the diff anyway.

## Adding a page

```bash
./01tisan make:view about                               # resources/views/about.bin
echo "GET /about about" | ./01tisan encode >> routes/web.bin
./01tisan make:test about                               # tests/about.bin
./01tisan test
```

## Adding a table

```bash
./01tisan make:model posts 'title*' body                # database/seeders/posts.bin + database/posts.bin
echo "GET /posts posts/index posts" | ./01tisan encode >> routes/web.bin
```

## Writing a test

A test file is a list of requests, separated by blank lines. Each one is the request (`METHOD PATH [BODY]`), the status you expect, then any number of lines the response must contain:

```
GET /users/2
200
ada@analytical.engine

POST /users name=&email=x
422
The name field is required.
```

Encode it with `./01tisan encode < users.txt > tests/users.bin`, then delete `users.txt` before `lint` finds it.

## Changing the framework

`01tisan` is machine code. To change it, change the bits. `./01tisan source` prints all of them.

Please describe your change in the pull request in words. We will review it in bits.

## Code of Conduct

Be kind and respectful to everyone, including the people who have to review a diff made of `0` and `1`.
