<div align="center">

<img src="art/logo.svg" alt="Laravel Binary" width="620">

### The machine code framework for ambitious applications.

<p>
<img src="https://img.shields.io/badge/x86--64-native-ff2d20?style=flat-square" alt="x86-64 native">
<img src="https://img.shields.io/badge/compiler-eliminated-black?style=flat-square" alt="Compiler: eliminated">
<img src="https://img.shields.io/badge/dependencies-0-success?style=flat-square" alt="Dependencies: 0">
<img src="https://img.shields.io/badge/framework-16%20KB-blue?style=flat-square" alt="Framework: 16 KB">
<img src="https://img.shields.io/badge/readability-00000000%25-lightgrey?style=flat-square" alt="Readability: 00000000%">
<img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT">
</p>

**Machine code. Removing the compiler to eliminate the middleman.**

<table>
<tr><th></th><th>Laravel Binary</th><th>Laravel (PHP)</th></tr>
<tr><td>Framework size</td><td>🏆 <b>16 KB</b></td><td>Please don't <code>du -sh vendor/</code></td></tr>
<tr><td>Dependencies</td><td>🏆 <b>0</b></td><td>See <code>composer.lock</code>. Bring snacks.</td></tr>
<tr><td>Memory while serving</td><td>🏆 <b>72 KB</b></td><td>More</td></tr>
<tr><td>Middlemen between you and the CPU</td><td>🏆 <b>0</b></td><td>PHP, Zend, opcache, libc, …</td></tr>
<tr><td>Readable by humans</td><td>No</td><td>🏆 <b>Yes</b></td></tr>
</table>

<sub>Measured on our dev box after 15,000 requests. <a href="#performance">Full numbers</a> · Run it yourself: <code>./artisan serve</code></sub>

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

Laravel Binary is a modern, **AI-first, full-stack web framework** written directly in x86-64 machine code. The entire framework is one 16 KB file, `artisan`. It has no PHP, no libc, no interpreter, and no compiler. It talks straight to the Linux kernel. Your routes, views, stylesheets and database are written the way the CPU always wanted: in `0` and `1`.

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

- 🧭 **Expressive routing**: `routes/web.bin`, one route per line, with `{parameters}`
- 🥫 **Eloquent ORM**: tables are `database/*.bin`. Route model binding, `findOrFail`, and `create()` from a form
- 🔪 **Blade**: `{{ $user->name }}`, HTML-escaped, and `@foreach` … `@endforeach`
- 🎨 **Assets**: CSS, JS, SVG and images in `public/`, written in binary like everything else
- 🤖 **JSON APIs**: name a view `*.json` and it's served as `application/json`
- 💥 **Error pages**: a custom `404`, and a `500` when your bits are wrong
- 🔥 **Hot reload**: routes and views are re-read on every request. Save, refresh, done
- 🏭 **A built-in web server**: no nginx, no PHP-FPM. One socket, written in machine code
- 🧰 **Artisan**: `serve`, `route:list`, `inspire`, `about`, and a translator for the weak
- 🚫 **Controllers**: no. Controllers are a middleman

## A taste of Laravel Binary

### Routing

```
💾 routes/web.bin

00100011 00100000 01001101 01000101 01010100 01001000 01001111 01000100
00100000 00100000 01010000 01000001 01010100 01001000 00100000 00100000
00100000 00100000 00100000 00100000 00100000 00100000 00100000 00100000
00100000 00100000 00100000 00100000 00100000 01010110 01001001 01000101
01010111 00001010 01000111 01000101 01010100 00100000 00100000 00100000
...
```

Each line is `METHOD PATH VIEW`. The file above, translated for the reader's convenience:

```
# METHOD  PATH               VIEW
GET       /                  welcome
GET       /hello/{name}      hello
GET       /api/answer        answer.json
GET       /api/users/{id}    user.json
```

```
$ ./artisan route:list

  GET     / ................................................ welcome
  GET     /hello/{name} .................................... hello
  GET     /api/answer ...................................... answer.json
  GET     /api/users/{id} .................................. user.json

  Showing [4] routes
```

### Views

Views live in `resources/views/*.bin`. `{{ name }}` is replaced with the route parameter of the same name, HTML-escaped:

```
💾 resources/views/hello.bin   (excerpt, translated)

<h1>Hello, {{ name }}!</h1>
```

`/hello/Taylor` → **Hello, Taylor!** `/hello/<script>` → harmless. Even machine code does XSS protection.

### JSON APIs

If the view name ends in `.json`, the response is `application/json`:

```
GET /api/users/{id} user.json
```

```json
{"id": "{{ id }}", "name": "User {{ id }}", "type": "01101000 01110101 01101101 01100001 01101110"}
```

### Eloquent models

A model is a table, and a table is a file. `database/users.bin`, translated:

```
id|name|email|role
1|Taylor Otwell|taylor@laravel.com|Artisan
2|Ada Lovelace|ada@analytical.engine|First programmer
3|Alan Turing|alan@bletchley.park|Machine whisperer
```

The first line is the schema. Every line after it is a row. `|` separates the columns. The first column is the `id`.

Give a route a 4th field, the model, and it gets data:

```
# METHOD  PATH               VIEW               MODEL
GET       /users             users/index        users
GET       /users/{id}        users/show         users
POST      /users             /users             users
GET       /api/users         api/users.json     users
GET       /api/users/{id}    api/user.json      users
```

| Laravel                                   | Laravel Binary                                                    |
| ----------------------------------------- | ----------------------------------------------------------------- |
| `User::all()` + `@foreach`                | A route with a model and no `{id}`. The view loops with `@foreach` |
| `User::findOrFail($id)`                   | A route with a model and `{id}`. No such row? `404`              |
| `$user->name`                             | `{{ $user->name }}` (or `{{ name }}`, we're not picky)            |
| `User::create($request->all())`           | A route whose view starts with `/`: the form is saved, then you're redirected there |
| `$loop->last`                             | `{{ $loop->comma }}`: prints `,` on every row but the last. For JSON. You're welcome |
| Auto-increment                            | Highest `id` + 1. We count                                        |
| Migrations                                | Edit the first line                                               |

`resources/views/users/index.bin`, translated:

```blade
@foreach($users as $user)
  <tr><td>{{ $user->id }}</td><td>{{ $user->name }}</td><td>{{ $user->email }}</td></tr>
@endforeach
```

Submit the form on `/users`, and a new row is appended to `database/users.bin`. **In binary.** Your database is a file of `0`s and `1`s that grows as people sign up. Form values are `%`-decoded, and any `|` or line break in them becomes a space, so nobody can forge a row.

### Styling

Everything in `public/` is served as a file, minus the `.bin`: `public/css/app.css.bin` is `/css/app.css`. Yes, the stylesheet is binary too:

```
💾 public/css/app.css.bin

00111010 01110010 01101111 01101111 01110100 00100000 01111011 00001010
...
```

```html
<link rel="stylesheet" href="/css/app.css">
<link rel="icon" href="/favicon.svg">
```

`.css`, `.js`, `.svg`, `.png`, `.ico`, `.txt`, `.html` and `.json` get the right `Content-Type`. Since bits are bits, a PNG works too: `./artisan encode < logo.png > public/logo.png.bin`. Paths containing `..` are refused, so `public/` is a jail.

### Errors

| You did                                  | You get                                                       |
| ---------------------------------------- | ------------------------------------------------------------- |
| `GET /nope`                              | `404` rendered from `errors/404.bin`: `110010100 \| Not Found` |
| `GET /users/999`                         | `404`. `findOrFail` in machine code                           |
| A route points to a missing view         | `500`                                                         |
| You typed a `2` in a `.bin` file         | `500`, and you should feel bad                                |
| `./artisan decode` gets anything but bits | `ERROR  Only 0 and 1 are allowed. This is not a democracy.`   |

Every response is signed:

```
X-Powered-By: 01001100 01100001 01110010 01100001 01110110 01100101 01101100
```

### Artisan

```bash
./artisan serve [port]       # the web server, on 127.0.0.1:8000
./artisan route:list
./artisan encode             # human → machine (stdin → 0/1)
./artisan decode             # machine → human (cheating)
./artisan source             # the framework's source code. All of it.
./artisan inspire
./artisan about
./artisan make:model         # explains how to make a model, which is: type it
./artisan migrate            # explains why there is nothing to migrate
./artisan make:controller    # try it
```

```
$ ./artisan source
01111111 01000101 01001100 01000110 00000010 00000001 00000001 00000000
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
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

Non-English characters (`ä`, `€`, `🦄`) are several bytes in UTF-8. You're on your own there. Or see below.

### Noob Mode: `./artisan encode`

Can't type `01110000` from memory yet? No shame. (Some shame.) The framework comes with its own translator. Write normal text, and let the machine translate it into machine:

```bash
# a view
echo '<h1>Hi</h1>' | ./artisan encode > resources/views/hi.bin

# a whole HTML file
./artisan encode < my-page.html > resources/views/my-page.bin

# append a route, no need to touch the rest of the file
echo "GET /hi hi" | ./artisan encode >> routes/web.bin

# a stylesheet
./artisan encode < app.css > public/css/app.css.bin

# a new table, with its schema
echo "id|title|done" | ./artisan encode > database/todos.bin

# edit an existing file
./artisan decode < routes/web.bin > web.txt
nano web.txt
./artisan encode < web.txt > routes/web.bin && rm web.txt
```

Delete the `.txt` afterwards. If anyone sees human-readable source in your repo, it's over.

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
| Web server    | The one in `artisan`                                              |
| Patience      | Only for Hardcore Mode                                            |

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/xNiicki/laravel-binary.git my-app
   cd my-app
   ```

2. Start the server:

   ```bash
   ./artisan serve
   ```

   Port 8000 taken? `./artisan serve 8123`.

3. Open `http://127.0.0.1:8000`.

That's it. Nothing was installed. Nothing was compiled. There is no step 4.

To stop the server, press `Ctrl+C`. After changing a `.bin` file, do nothing: the next request picks it up.

### How it works

There is one file, `artisan`: a statically linked x86-64 ELF with no libc. It is the web server, the router, the template engine and the console:

- `./artisan serve` opens a TCP socket on `127.0.0.1` and handles one connection at a time. For every request it parses the request line, decodes `routes/web.bin` from bits, finds the first matching route, decodes the view from bits, fills in `{{ }}`, and writes the response. No caching. Machine code is fast enough to just do it again.
- If the route has a model, it also decodes `database/<model>.bin`: one row for `{id}` routes, all rows for `@foreach`. A route that redirects saves the posted form first, by encoding a new row into bits and appending it to the file.
- If no route matches, it looks for `public/<path>.bin` and serves that, decoded.
- `./artisan route:list`, `encode`, `decode`, `inspire` and `about` are console commands in the same file.
- Every `.bin` file is decoded the same way: skip whitespace, collect 8 bits, emit a byte. Anything else aborts.

### Directory structure

```
my-app/
├── artisan                     # the framework. All 16 KB of it
├── database/
│   └── users.bin               # a model, a table and a migration, all in one
├── public/
│   ├── css/app.css.bin         # the stylesheet. In binary
│   └── favicon.svg.bin         # the favicon. In binary
├── resources/views/
│   ├── welcome.bin             # the welcome page
│   ├── hello.bin               # route parameters
│   ├── users/index.bin         # @foreach and a form that writes to the database
│   ├── users/show.bin          # route model binding
│   ├── api/users.json.bin      # a JSON API over a model
│   ├── api/user.json.bin       # one user, as JSON
│   ├── answer.json.bin         # the answer
│   └── errors/404.bin          # 110010100 | Not Found
└── routes/
    └── web.bin                 # web.php, but honest
```

No `app/`: controllers are middlemen, and models live in `database/`. No `vendor/`: dependencies are middlemen. No `bootstrap/`: the CPU bootstraps itself.

## Performance

A single client sending sequential requests to `./artisan serve` on our dev box, 3,000 requests per route. Every request re-reads and decodes the route file, the view and the table from bits. There is no cache. Caches are middlemen.

| Route            | What it does                                | Requests / sec | p50 latency | p99 latency |
| ---------------- | ------------------------------------------- | -------------- | ----------- | ----------- |
| `/`              | welcome page                                | **3,447**      | 0.17 ms     | 1.68 ms     |
| `/users`         | table + `@foreach`                          | **3,090**      | 0.29 ms     | 0.84 ms     |
| `/users/2`       | `findOrFail`                                | **5,162**      | 0.11 ms     | 0.81 ms     |
| `/api/users`     | table + `@foreach` as JSON                  | **4,967**      | 0.10 ms     | 0.47 ms     |
| `/css/app.css`   | binary stylesheet                           | **3,013**      | 0.28 ms     | 1.06 ms     |

Memory after 15,000 requests: **72 KB**. `malloc` is a middleman.

## Battle-tested without a compiler

Without a compiler or a runtime, nothing protects you from the operating system. Building a web server in machine code surfaced some features nobody mentions. Every one of these is real, and every workaround is in the bits:

| Discovery                                                                                     | Workaround                                                  |
| --------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| A browser that closes the tab mid-response sends `SIGPIPE`, which kills the whole server      | Responses go out with `MSG_NOSIGNAL`                        |
| A client that connects and says nothing blocks the server forever                             | `SO_RCVTIMEO`: you get 5 seconds, then you're out           |
| The smallest build has one memory segment that is writable *and* executable                   | We spent 4 KB of the 16 on security                         |
| A form field containing `\|` or a line break could forge extra rows in the database           | They're turned into spaces before the row is written        |
| `/css/../../routes/web` is a valid-looking path                                               | Any `..` in a path is a 404. `public/` is a jail            |
| `/hello/<script>` is a valid route parameter                                                  | Hand-written HTML escaping for `& < > " '`                  |
| Restarting the server made the port "already in use" for a minute                             | `SO_REUSEADDR`                                              |

We consider these features. They keep the framework honest.

## Roadmap

Laravel Binary is in **early development**. Our AI agents are working hard to close the gap between announced functionality and existing functionality.

| Feature                                    | Status                   |
| ------------------------------------------ | ------------------------ |
| This README                                | ✅ Shipped               |
| A web server in machine code               | ✅ Shipped, surprisingly |
| Routing with `{parameters}`                | ✅ Shipped               |
| Views with escaped `{{ }}`                 | ✅ Shipped               |
| JSON APIs                                  | ✅ Shipped               |
| Eloquent (binary driver)                   | ✅ Shipped               |
| `@foreach`                                 | ✅ Shipped               |
| Forms and `create()`                       | ✅ Shipped               |
| Stylesheets, in binary                     | ✅ Shipped               |
| `%20` in URLs                              | ✅ Shipped               |
| Hot reload                                 | ✅ Shipped, by accident  |
| Updating and deleting rows                 | 🤖 Agent assigned        |
| `@if`                                      | 🤖 Agent assigned        |
| CSRF protection                            | 🤖 Agent assigned        |
| Validation                                 | 🤖 Agent assigned        |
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

Thank you for considering contributing to Laravel Binary! Pull requests are welcome. Please:

- Keep it binary. A pull request containing human-readable source will be closed with a polite `01101110 01101111`.
- Hardcore Mode is preferred. Noob Mode is tolerated.
- Test your change with `./artisan serve` and a browser. The browser is the test suite.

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
