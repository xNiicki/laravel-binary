<div align="center">

<img src="art/logo.svg" alt="Laravel Binary" width="620">

### The machine code framework for ambitious applications.

<p>
<img src="https://img.shields.io/badge/x86--64-native-ff2d20?style=flat-square" alt="x86-64 native">
<img src="https://img.shields.io/badge/compiler-eliminated-black?style=flat-square" alt="Compiler: eliminated">
<img src="https://img.shields.io/badge/dependencies-0-success?style=flat-square" alt="Dependencies: 0">
<img src="https://img.shields.io/badge/framework-28%20KB-blue?style=flat-square" alt="Framework: 28 KB">
<img src="https://img.shields.io/badge/readability-0%25-lightgrey?style=flat-square" alt="Readability: 0%">
<img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT">
</p>

**Machine code. Removing the compiler to eliminate the middleman.**

<table>
<tr><th></th><th>Laravel Binary</th><th>Laravel 13 (PHP)</th></tr>
<tr><td>Requests / sec, <code>GET /users/2</code></td><td>🏆 <b>7,173</b></td><td>64</td></tr>
<tr><td>Requests / sec, <code>GET /api/users</code></td><td>🏆 <b>7,858</b></td><td>74</td></tr>
<tr><td>Framework size</td><td>🏆 <b>28 KB</b></td><td>72 MB of <code>vendor/</code></td></tr>
<tr><td>Packages installed</td><td>🏆 <b>0</b></td><td>110</td></tr>
<tr><td>Readable by humans</td><td>No</td><td>🏆 <b>Yes</b></td></tr>
</table>

<sub>Same machine, same client, same pages. <a href="#performance">Full benchmark</a> · Run it yourself: <code>./01tisan serve</code></sub>

<br><br>

<table><tr><td align="center">

💾 **Your code ends up as machine code anyway.**<br>
So why does every framework make you wait for a compiler? 🤔<br>
<sub>We removed it. You now write what the CPU reads. Directly. In <code>0</code> and <code>1</code>.</sub>

</td></tr></table>

🧩 **Part of the movement:** Laravel Binary proudly follows<br>
**[Laravel for Laravel Ports](https://github.com/pihedy/laravel-for-laravel-ports)**, the collection of Laravel ports nobody asked for.<br>
<sub>Rust, Go, COBOL, BASIC, emoji… and now the bits underneath all of them. 🔌</sub>

[About](#about-laravel-binary) ·
[Why Binary?](#why-binary) ·
[A Taste](#a-taste-of-laravel-binary) ·
[Writing Code](#writing-code) ·
[Getting Started](#getting-started) ·
[Performance](#performance) ·
[Battle-tested](#battle-tested-without-a-compiler) ·
[Roadmap](#roadmap) ·
[Contributing](#contributing)

</div>

---

> [!IMPORTANT]
> **Laravel Binary is an unofficial, satirical project.** It is not affiliated with, endorsed by, or connected to Laravel or Laravel Holdings Inc. "Laravel" is used here purely for parody and commentary.

---

## About Laravel Binary

Software development is changing. As AI agents become increasingly capable of writing and maintaining application code, the programming language itself is becoming less relevant. Developers no longer need to understand every line of code their applications execute.

Laravel now runs on Rust. Laravel now runs on Go. Somebody ported it to COBOL, then to BASIC, then to emoji.

But every one of those ports still has a **middleman**: an interpreter, a compiler, a runtime, a toolchain. And at the end of the day, all of them turn your code into the same thing: **machine code.**

So we asked ourselves the obvious question: **why not just write that?**

Laravel Binary is a modern, **AI-first, full-stack web framework** written directly in x86-64 machine code. The entire framework is one 28 KB file, `01tisan`. It has no PHP, no libc, no interpreter, and no compiler. It talks straight to the Linux kernel. Your routes, views, layouts, stylesheets, database, tests and even your log file are written the way the CPU always wanted: in `0` and `1`.

## Why Binary?

Every programming language ever invented is a translation layer for binary. We removed the translation layer.

|                              | PHP                     | Binary                                  |
| ---------------------------- | ----------------------- | --------------------------------------- |
| Characters in the alphabet   | ~95                     | **2**                                   |
| Keywords to learn            | ~70                     | **0**                                   |
| Syntax errors                | Many kinds              | **One kind: "that's not a 0 or a 1"**   |
| Compiler / interpreter       | Required                | **Eliminated**                          |
| Runs on                      | Anything with PHP       | **Exactly one CPU family, as intended** |
| Tabs vs. spaces debate       | Ongoing                 | **Whitespace is ignored. Debate over.** |
| Context for your AI agent    | Limited                 | **8× more tokens per character**        |

## Built for the AI era

Historically, writing a web application in raw bits has been considered a bad idea. With modern AI agents, we believe this is no longer a limitation.

Your agent reads `01111011` as easily as `{`. You never read either.

> You focus on your ideas.
> Your agent focuses on the bits.
> Nobody focuses on maintaining it.

## Everything you love about Laravel

- 🧭 **Expressive routing**: `routes/web.bin`, one route per line, with `{parameters}`, a model and middleware
- 🥫 **Eloquent ORM**: tables are `database/*.bin`. Route model binding, `findOrFail`, `create()` from a form
- 🔪 **Blade**: `@extends`, `@section`, `@yield`, `@foreach`, `@csrf`, `{{ }}` escaped, `{!! !!}` raw
- ✅ **Validation**: mark a column `name*` and it's required. Otherwise `422`
- 🛡️ **CSRF protection**: `@csrf` in the form, `419` without it
- 🔐 **API authentication**: Bearer tokens from `database/tokens.bin`, `401` without one
- 💥 **Errors**: `401`, `404`, `405`, `419`, `422`, `500`, each with its own signal, as HTML or JSON
- 🌱 **Migrations and seeders**: `migrate`, `migrate:fresh --seed`, `db:seed`
- 🧪 **Testing**: `./01tisan test`, with `assertStatus` and `assertSee`, and a rolled-back database
- 🎨 **Assets**: CSS, JS, SVG and images in `public/`, in binary like everything else
- 📜 **Logging**: `storage/logs/laravel.log.bin`. In binary. Obviously
- 🔥 **Hot reload**: edit a file, refresh. No build step, because there is no build
- 🔰 **Noob Mode detection**: files made with `encode` put a badge on every page and API response that uses them
- 🧰 **01tisan**: `serve`, `route:list`, `test`, `lint`, `call`, `make:*`, `migrate`, `inspire`, `about`
- 🚫 **Controllers**: no. Controllers are a middleman

## A taste of Laravel Binary

### Routing

```
💾 routes/web.bin

00100011 00100000 01001101 01000101 01010100 01001000 01001111 01000100
00100000 00100000 01010000 01000001 01010100 01001000 00100000 00100000
...
```

Each line is `METHOD PATH VIEW [MODEL] [MIDDLEWARE]`. The file above, translated for the reader's convenience:

```
# METHOD  PATH               VIEW               MODEL    MIDDLEWARE
GET       /                  welcome
GET       /hello/{name}      hello
GET       /users             users/index        users
GET       /users/{id}        users/show         users
POST      /users             /users             users
GET       /api/answer        answer.json
GET       /api/users         api/users.json     users
GET       /api/users/{id}    api/user.json      users    auth
```

```
$ ./01tisan route:list

  GET     / ................................................ welcome
  GET     /hello/{name} .................................... hello
  GET     /users ........................................... users/index  → users
  GET     /users/{id} ...................................... users/show  → users
  POST    /users ........................................... /users  → users
  GET     /api/answer ...................................... answer.json
  GET     /api/users ....................................... api/users.json  → users
  GET     /api/users/{id} .................................. api/user.json  → users  [auth]

  Showing [8] routes
```

A view that starts with `/` is a redirect. A view ending in `.json` is served as `application/json`. Use `-` as the model when a route needs middleware but no table.

### Eloquent models

A model is a table, and a table is a file. `database/users.bin`, translated:

```
id|name*|email*|role
1|Taylor Otwell|taylor@laravel.com|Artisan
2|Ada Lovelace|ada@analytical.engine|First programmer
3|Alan Turing|alan@bletchley.park|Machine whisperer
```

The first line is the schema. `|` separates the columns, the first column is the `id`, and a `*` makes a column required.

| Laravel                                   | Laravel Binary                                                    |
| ----------------------------------------- | ----------------------------------------------------------------- |
| `User::all()` + `@foreach`                | A route with a model and no `{id}`. The view loops with `@foreach` |
| `User::findOrFail($id)`                   | A route with a model and `{id}`. No such row? `404`              |
| `$user->name`                             | `{{ $user->name }}`                                               |
| `User::create($request->validated())`     | A route whose view starts with `/`: validate, save, redirect     |
| `'name' => 'required'`                    | `name*` in the schema                                             |
| `$loop->last`                             | `{{ $loop->comma }}`: `,` on every row but the last. For JSON     |
| Auto-increment                            | Highest `id` + 1. We count                                        |

Submit the form on `/users`, and a new row is appended to `database/users.bin`. **In binary.** Your database is a file of `0`s and `1`s that grows as people sign up. Any `|` or line break in a form value becomes a space, so nobody can forge a row.

### Blade

Layouts work the way you know them. `resources/views/users/index.bin`, translated:

```blade
@extends('layouts.app')

@section('title', 'Users')

@section('content')
  <table>
@foreach($users as $user)
    <tr><td>{{ $user->id }}</td><td>{{ $user->name }}</td><td>{{ $user->email }}</td></tr>
@endforeach
  </table>

  <form method="post" action="/users">
    @csrf
    <input name="name"> <input name="email"> <button>Create user</button>
  </form>
@endsection
```

`resources/views/layouts/app.bin` has the `<html>`, the nav and the stylesheet, plus `@yield('title')` and `@yield('content')`. `{{ }}` escapes, `{!! !!}` doesn't, and `/hello/<script>` stays harmless.

### Security

- **CSRF**: every page gets a session cookie. `@csrf` puts the matching token in the form. A `POST` without both gets `419 Page Expired`. Routes under `/api/` are exempt, like Laravel's `api` group.
- **API auth**: give a route `auth` as its 5th field, and it wants `Authorization: Bearer <token>`, checked against `database/tokens.bin`:

```console
$ curl localhost:8000/api/users/1
{"status": 401, "message": "EACCES: Permission denied. Send a valid Authorization: Bearer <token> header."}

$ curl -H "Authorization: Bearer binary-demo-token" localhost:8000/api/users/1
{"id": 1, "name": "Taylor Otwell", "email": "taylor@laravel.com", "role": "Artisan"}
```

### Errors

Every error is the signal a machine code program would really die of. Error pages live in `resources/views/errors/<code>.bin` and extend `errors.minimal`, just like Laravel's. Under `/api/`, errors are JSON.

| You did                                  | You get                                                         |
| ---------------------------------------- | --------------------------------------------------------------- |
| `GET /nope`                              | `404` · `110010100` · SIGSEGV: Segmentation fault. Nothing is mapped at this address. |
| `GET /users/999`                         | `404`, `findOrFail` in machine code                             |
| `DELETE /users`                          | `405` · `110010101` · SIGILL: Illegal instruction.             |
| Forgot `@csrf`                           | `419` · `110100011` · SIGALRM: Page expired.                   |
| Submitted an empty name                  | `422` · `110100110` · SIGFPE: The name field is required.     |
| `GET /api/users/1` without a token       | `401` · `110010001` · EACCES: Permission denied.               |
| Typed a `2` in a `.bin` file             | `500` · `111110100` · SIGBUS: Bus error.                       |

### Styling

Everything in `public/` is served as a file, minus the `.bin`: `public/css/app.css.bin` is `/css/app.css`. Yes, the stylesheet is binary too:

```
💾 public/css/app.css.bin

00111010 01110010 01101111 01101111 01110100 00100000 01111011 00001010
...
```

`.css`, `.js`, `.svg`, `.png`, `.ico`, `.txt`, `.html` and `.json` get the right `Content-Type`. Paths containing `..` are refused, so `public/` is a jail.

### Testing

Tests are binary too. `tests/users.bin`, translated:

```
GET /users/2
200
ada@analytical.engine

POST /users name=&email=nobody%40example.com
422
The name field is required.
```

Each test is a request, the status you expect, and any text the response must contain. A blank line starts the next one.

```console
$ ./01tisan test

  tests/users.bin
  ✓ GET /users
  ✓ GET /users/2
  ✓ GET /users/999
  ✓ POST /users
  ✓ POST /users
  ✓ POST /users
  ...

  Tests:    17 passed (39 assertions)
```

Tests run without a server, and every database write is rolled back. (It is never written. That's the most reliable rollback there is.) `./01tisan call GET /users/2` makes a single request the same way and prints the raw response.

### Migrations and seeders

`database/seeders/<table>.bin` holds a table's schema and its seed rows.

```console
$ ./01tisan migrate:fresh --seed

  INFO  Dropping all rows.
  INFO  Seeding database.

  tokens.bin ..................................... DONE
  users.bin ...................................... DONE
```

`migrate` creates the tables that are missing, `migrate:fresh` empties them, `db:seed` and `--seed` fill them, and `make:model posts title body` writes a new schema for you.

### Lint

```console
$ ./01tisan lint

  PASS  25 files checked. Readability: 0%.
```

It fails if any file in `routes/`, `resources/`, `database/`, `public/` or `tests/` is readable by humans, or if a `.bin` file has something other than `0` and `1` in it. It also counts the files written in [Noob Mode](#noob-mode-comes-with-a-badge). Put it in CI.

### Logs

```console
$ head -c 71 storage/logs/laravel.log.bin
01011011 00110010 00110000 00110010 00110110 00101101 00110001 00110010

$ ./01tisan decode < storage/logs/laravel.log.bin
[2026-12-03 10:08:47] local.INFO: 200 GET /api/users/2
[2026-12-03 10:08:47] local.INFO: 405 PUT /users
```

### 01tisan

```console
$ ./01tisan
  about             Display basic information about your application
  call              Make a request without a server   (call GET /users/1 [body])
  decode            Translate machine to human        (stdin 0/1 -> stdout)
  encode            Translate human to machine        (stdin -> stdout 0/1)
  inspire           Display an inspiring quote
  lint              Fail if any file in the app is readable by humans
  route:list        List all registered routes
  serve             Serve the application             (serve [port])
  source            View the framework source code
  test              Run the tests in tests/
 db
  db:seed           Copy database/seeders into the database
 make
  make:controller   Create a new controller class
  make:middleware   Create a new middleware class
  make:model        Create a table and its seeder     (make:model posts title body)
  make:test         Create a new test file            (make:test users)
  make:view         Create a new view                 (make:view about)
 migrate
  migrate           Create missing tables from database/seeders
  migrate:fresh     Drop all rows                     (--seed to reseed)
```

`make:view`, `make:model` and `make:test` write real files (in binary) and never overwrite one. `make:controller` and `make:middleware` explain why you don't need one.

```console
$ ./01tisan source
01111111 01000101 01001100 01000110 00000010 00000001 00000001 00000000
...
```

The framework is open source. That is the source.

## Writing code

### Hardcore Mode: the official way

This is how Laravel Binary is meant to be written. You open your editor and type bits.

Every 8 bits are one character. Spaces and line breaks between them are ignored, so format them however you like. Anything that is not `0`, `1` or whitespace is a fatal error.

```
01001000 01101001
```

That says `Hi`. Congratulations, you can now read Laravel Binary.

**Your first route.** You want `/hi` to show the view `hi`, so you type `GET /hi hi` and a line break into `routes/web.bin`:

```
01000111 01000101 01010100 00100000 00101111 01101000 01101001 00100000
01101000 01101001 00001010
```

Spelled out:

```
01000111 G     01000101 E     01010100 T     00100000 (space)
00101111 /     01101000 h     01101001 i     00100000 (space)
01101000 h     01101001 i     00001010 (line break: end of route)
```

**Your first view.** Create `resources/views/hi.bin` and type `<h1>Hi</h1>`:

```
00111100 01101000 00110001 00111110 01001000 01101001 00111100 00101111
01101000 00110001 00111110 00001010
```

Visit `http://127.0.0.1:8000/hi`. You just shipped a feature without a compiler.

#### Cheat sheet

You don't need a table. Real artisans compute:

| What             | Pattern                                         | Example                                        |
| ---------------- | ----------------------------------------------- | ---------------------------------------------- |
| Uppercase letter | `010` + its position in the alphabet as 5 bits  | `H` is letter 8 → `010` `01000` → `01001000`   |
| Lowercase letter | `011` + its position as 5 bits                  | `i` is letter 9 → `011` `01001` → `01101001`   |
| Digit            | `0011` + the digit as 4 bits                    | `7` → `0011` `0111` → `00110111`               |

The ones you'll type most:

| Char  | Bits       | Char       | Bits       |
| ----- | ---------- | ---------- | ---------- |
| space | `00100000` | line break | `00001010` |
| `/`   | `00101111` | `"`        | `00100010` |
| `<`   | `00111100` | `>`        | `00111110` |
| `{`   | `01111011` | `}`        | `01111101` |
| `=`   | `00111101` | `:`        | `00111010` |
| `,`   | `00101100` | `.`        | `00101110` |
| `@`   | `01000000` | `\|`       | `01111100` |

Non-English characters (`ä`, `€`, `🦄`) are several bytes in UTF-8. You're on your own there. Or see below.

### Noob Mode: `./01tisan encode`

Can't type `01110000` from memory yet? No shame. (Some shame.) The framework comes with its own translator. Write normal text, and let the machine translate it into machine:

```bash
# a new view, from a template
./01tisan make:view about

# any file
./01tisan encode < my-page.html > resources/views/my-page.bin
./01tisan encode < app.css > public/css/app.css.bin

# append a route, no need to touch the rest of the file
echo "GET /about about" | ./01tisan encode >> routes/web.bin

# edit an existing file
./01tisan decode < routes/web.bin > web.txt
nano web.txt
./01tisan encode < web.txt > routes/web.bin && rm web.txt
```

Delete the `.txt` afterwards. `./01tisan lint` will find it if you don't.

#### Noob Mode comes with a badge

There is one requirement. `./01tisan encode` and the `make:*` generators add a line to every file they write: an invisible line made of a tab, a space and a tab. Whitespace is ignored, so your bits still work. But the framework notices. If a route file, view, layout or asset written in Noob Mode is used to answer a request, the response says so:

| Response            | What it gets                                                                     |
| ------------------- | -------------------------------------------------------------------------------- |
| Every response      | `X-Noob-Mode: Created with Laravel Binary in noob mode`                          |
| HTML                | a red "Created with Laravel Binary in noob mode" badge in the corner of the page |
| JSON object         | `{"noob_mode": "Created with Laravel Binary in noob mode", ...}`                 |
| JSON list           | `{"noob_mode": "Created with Laravel Binary in noob mode", "data": [...]}`       |
| CSS / JS            | `/* Created with Laravel Binary in noob mode */`                                 |

Your route file is used by every request, so one `encode >> routes/web.bin` puts the badge on every page and every API call. Tables and the log file don't count: the framework writes those itself.

`./01tisan lint` tells you where you stand:

```console
$ ./01tisan lint
  3 file(s) written in Noob Mode. We can tell.

  PASS  27 files checked. Readability: 0%.
```

To lose the badge, type the file again in Hardcore Mode. (Or delete the line. It's whitespace. We can't stop you. But you'll know.)

## Getting started

### Requirements

| Component     | Supported                                                         |
| ------------- | ----------------------------------------------------------------- |
| CPU           | x86-64. Other CPUs speak a different binary. That's a them problem |
| OS            | Linux. The framework talks to the kernel directly, by syscall number |
| PHP           | Not needed. Not wanted.                                           |
| Composer      | See PHP                                                           |
| Docker        | No                                                                |
| Database      | `database/*.bin`. Your data is already binary                     |
| Compiler      | Eliminated                                                        |
| Web server    | The one in `01tisan`                                              |
| Patience      | Only for Hardcore Mode                                            |

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/xNiicki/laravel-binary.git my-app
   cd my-app
   ```

2. Start the server:

   ```bash
   ./01tisan serve
   ```

   Port 8000 taken? `./01tisan serve 8123`.

3. Open `http://127.0.0.1:8000`.

4. Optional: check that everything works:

   ```bash
   ./01tisan test
   ```

That's it. Nothing was installed. Nothing was compiled. To stop the server, press `Ctrl+C`. After changing a `.bin` file, do nothing: the next request picks it up. To reset the database, `./01tisan migrate:fresh --seed`.

### How it works

There is one file, `01tisan`: a statically linked x86-64 ELF with no libc. It is the web server, the router, the template engine, the ORM, the test runner and the console:

- `./01tisan serve` opens a TCP socket on `127.0.0.1` and handles one connection at a time. For every request it decodes `routes/web.bin`, finds the first matching route, checks its middleware and CSRF, loads the model's table, renders the view and its layout, and sends the response in a single `sendmsg`.
- Every `.bin` file is decoded the same way: skip whitespace, collect 8 bits, emit a byte. Anything else aborts.
- Decoded files are cached in memory, keyed by inode, size and modification time. Edit a file and the next request sees it. Don't, and it is never decoded twice.
- Writes go the other way: a new row is encoded into bits and appended to the table. So is every log line.
- If no route matches, it looks for `public/<path>.bin`.
- `./01tisan test` and `./01tisan call` feed requests straight into the same code, with no socket.

### Directory structure

```
my-app/
├── 01tisan                     # the framework. All 28 KB of it
├── database/
│   ├── users.bin               # a table: schema on line 1, then rows
│   ├── tokens.bin              # API tokens
│   └── seeders/                # what migrate:fresh --seed restores
├── public/
│   ├── css/app.css.bin         # the stylesheet. In binary
│   └── favicon.svg.bin         # the favicon. In binary
├── resources/views/
│   ├── layouts/app.bin         # the layout: @yield('title'), @yield('content')
│   ├── welcome.bin
│   ├── hello.bin               # route parameters
│   ├── users/index.bin         # @foreach and a form with @csrf
│   ├── users/show.bin          # route model binding
│   ├── api/users.json.bin      # a JSON API over a model
│   ├── api/user.json.bin       # one user, as JSON, behind auth
│   └── errors/                 # 401 404 405 419 422 500, extending errors.minimal
├── routes/
│   └── web.bin                 # web.php, but honest
├── storage/logs/               # laravel.log.bin, created on first serve
└── tests/                      # *.bin, run with ./01tisan test
```

No `app/`: controllers are middlemen, and models live in `database/`. No `vendor/`: dependencies are middlemen. No `bootstrap/`: the CPU bootstraps itself.

## Performance

<p align="center"><img src="docs/benchmark.svg" width="720" alt="Requests per second: Laravel Binary 7,173 vs Laravel 64 on GET /users/2, and 7,858 vs 74 on GET /api/users"></p>

We gave both frameworks the same machine, the same single-client benchmark and the same two pages: a user page that extends a layout and loads one row, and a JSON list of all users. Laravel 13.45 is a stock install in production mode on PHP 8.4: OPcache on, `php artisan optimize`, SQLite, and its default database sessions, served by `php -S`. Laravel Binary is served by `./01tisan serve`. Both handle one request at a time.

| Route            | What it does                    | Laravel Binary | Laravel (PHP) |
| ---------------- | ------------------------------- | -------------: | ------------: |
| `/`              | welcome page with layout        | **8,722** req/s |             |
| `/users`         | table + `@foreach` + `@csrf`    | **8,294** req/s |             |
| `/users/2`       | `findOrFail` + layout           | **7,173** req/s | 64 req/s     |
| `/api/users`     | table + `@foreach` as JSON      | **7,858** req/s | 74 req/s     |
| `/css/app.css`   | binary stylesheet               | **11,875** req/s |             |

That's roughly **100× faster**, while checking every file for changes on every request and writing every request to a log file. In bits. The machine is shared with other work, so absolute numbers move between runs; the ratio doesn't. Memory after 45,000 requests: **1.8 MB**.

Laravel is faster at one thing: being read by a human. We excluded that category.

## Battle-tested without a compiler

Without a compiler or a runtime, nothing protects you from the operating system. Every one of these is real, and every workaround is in the bits:

| Discovery                                                                                     | Workaround                                                  |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| A browser that closes the tab mid-response sends `SIGPIPE`, which kills the whole server      | Responses go out with `MSG_NOSIGNAL`                        |
| A client that connects and says nothing blocks the server forever                             | `SO_RCVTIMEO`: you get 5 seconds, then you're out           |
| The smallest build has one memory segment that is writable *and* executable                   | We spent 4 KB on security                                   |
| `/hello/<script>` is a valid route parameter                                                  | Hand-written HTML escaping for `& < > " '`                  |
| A form field containing `\|` or a line break could forge extra rows in the database           | They're turned into spaces before the row is written        |
| `/css/../../routes/web` is a valid-looking path                                               | Any `..` in a path is a 404. `public/` is a jail            |
| A 200 KB form value doesn't fit in a row                                                      | Rows are capped at 4 KB. The request gets a `422`, the database gets nothing |
| `mkdir -p` writes into the path it creates, and the log path lived in read-only memory        | Paths are copied before anyone writes to them               |
| Adding layouts, CSRF and logging made pages slower                                             | A decode cache, the log file kept open, one `sendmsg` per response. No page got slower, three got 17–41% faster |

We consider these features. They keep the framework honest.

## Versioning

Laravel Binary follows [Semantic Versioning](https://semver.org), with every part written as a 4-bit binary number. The `v` is binary too: `01110110`. So the first release is `01110110-0000.0001.0000`, the next feature release is `01110110-0000.0010.0000`, and the next fix is `01110110-0000.0001.0001`.

Each part counts from `0000` to `1111`, so there will be at most 15 releases of each kind. After `1111.1111.1111`, the version overflows to `0000.0000.0000`. We consider this a feature.

## Roadmap

Laravel Binary is in **early development**. Our AI agents are working hard to close the gap between announced functionality and existing functionality. The full list is in [ROADMAP.md](ROADMAP.md).

| Feature                                    | Status                   |
| ------------------------------------------ | ------------------------ |
| A web server in machine code               | ✅ Shipped, surprisingly |
| Routing, Eloquent, Blade, layouts          | ✅ Shipped               |
| CSRF, validation, API auth                 | ✅ Shipped               |
| Migrations, seeders, tests, lint           | ✅ Shipped               |
| A log file in binary                       | ✅ Shipped               |
| Updating and deleting rows                 | 🤖 Agent assigned        |
| `@if`, `@include`                          | 🤖 Agent assigned        |
| Middleware chains                          | 🤖 Agent assigned        |
| More than one request at a time            | 🤖 Agent assigned        |
| ARM support                                | 💭 Different binary. Under consideration |
| Controllers                                | 🚫 Middleman             |
| A compiler                                 | 🚫 That's the whole point |

## Agentic development

Laravel Binary is designed to be written by AI agents from day one. For the best results:

1. Describe what you want in plain language.
2. Let your agent generate the `0`s and the `1`s.
3. Commit with confidence.
4. Do not read the diff. It's 8 bits per character.

## Philosophy

We believe that developers should never be limited by their choice of programming language, their understanding of the underlying technology, or the existence of a programming language at all.

**The future of web development is `01100010 01101001 01101110 01100001 01110010 01111001`.**

## Contributing

Thank you for considering contributing to Laravel Binary! Pull requests are welcome. The short version: keep it binary, and keep `./01tisan lint` and `./01tisan test` green. The long version is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Code of Conduct

Be kind and respectful to everyone, including the people who have to review a diff made of `0` and `1`.

## Security Vulnerabilities

If you discover a security vulnerability in Laravel Binary, please report it privately through [GitHub Security Advisories](../../security/advisories/new) rather than opening a public issue. Please tell us which bit. We'll flip it.

## License

Laravel Binary is open-sourced software licensed under the [MIT license](LICENSE), or in the framework's native tongue: `01001101 01001001 01010100`.

---

<div align="center">

**Laravel Binary `01`** Machine code. Removing the compiler to eliminate the middleman.

<sub>Laravel Binary is an unofficial satirical project and is not affiliated with Laravel or Laravel Holdings Inc.</sub>

</div>
