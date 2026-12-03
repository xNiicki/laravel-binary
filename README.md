<div align="center">

<img src="assets/icon.svg" width="96" height="96" alt="Laravel Binary">

# Laravel Binary

### Machine code. Removing the compiler to eliminate the middleman.

![x86-64](https://img.shields.io/badge/x86--64-native-ff2d20?style=flat-square)
![dependencies](https://img.shields.io/badge/dependencies-0-success?style=flat-square)
![framework size](https://img.shields.io/badge/framework-12%20KB-blue?style=flat-square)
![languages](https://img.shields.io/badge/languages-none-lightgrey?style=flat-square)
![readability](https://img.shields.io/badge/readability-00000000%25-lightgrey?style=flat-square)

**Write once. Execute directly. Read never.**

</div>

---

Every Laravel port so far still has a middleman: an interpreter, a compiler, a runtime, a
`node_modules` folder the size of a small moon. **Laravel Binary removes all of them.**

The framework is one file, `artisan`: 12 KB of x86-64 machine code. No PHP, no libc, no
interpreter, no package manager. It talks straight to the Linux kernel.

And your application? You write it the way the CPU always wanted: **in `0` and `1`.**

```
01001000 01101001
```

That says `Hi`. Congratulations, you can now read Laravel Binary.

---

## Table of contents

- [Getting started](#getting-started)
- [How it works](#how-it-works)
- [Hardcore Mode: the official way](#hardcore-mode-the-official-way)
- [Noob Mode: `./artisan encode`](#noob-mode-artisan-encode)
- [Building an application](#building-an-application)
- [Artisan commands](#artisan-commands)
- [What you cannot build](#what-you-cannot-build)
- [FAQ](#faq)

---

## Getting started

Requirements: an x86-64 Linux machine. That's it. That's the list.

```bash
git clone https://github.com/xNiicki/laravel-binary && cd laravel-binary
./artisan serve
```

Open <http://127.0.0.1:8000>. Nothing was installed. Nothing was compiled.
Port taken? `./artisan serve 8123`.

> On a Mac or ARM? Your CPU speaks a different binary. Use an x86-64 Linux box or VM.

## How it works

An application is two kinds of files:

```
routes/web.bin              ← your routes
resources/views/*.bin       ← your pages (HTML or JSON)
```

Every `.bin` file is plain text that contains only `0`, `1` and whitespace. Every 8 bits make
one character. Spaces and line breaks between them are ignored, so format them however you like.
Anything else in the file is a fatal error:

```
ERROR  Only 0 and 1 are allowed. This is not a democracy.
```

The framework reads your files on every request, so there's nothing to compile, build or restart.
Save the file and refresh.

---

## Hardcore Mode: the official way

This is how Laravel Binary is meant to be written. You open your editor and type bits.

### Your first route

You want the URL `/hi` to show the view `hi`. A route is one line: `METHOD PATH VIEW`.
So you type `GET /hi hi` and a line break, in binary, into `routes/web.bin`:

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

### Your first view

Create `resources/views/hi.bin` and type `<h1>Hi</h1>`:

```
00111100 01101000 00110001 00111110 01001000 01101001 00111100 00101111
01101000 00110001 00111110 00001010
```

Visit <http://127.0.0.1:8000/hi>. You just shipped a feature without a compiler.

### Cheat sheet

You don't need a table. Real artisans compute:

| What | Pattern | Example |
|---|---|---|
| Uppercase letter | `010` + its position in the alphabet as 5 bits | `H` is letter 8 → `010` `01000` → `01001000` |
| Lowercase letter | `011` + its position as 5 bits | `i` is letter 9 → `011` `01001` → `01101001` |
| Digit | `0011` + the digit as 4 bits | `7` → `0011` `0111` → `00110111` |

The ones you'll type most:

| Char | Bits | Char | Bits |
|---|---|---|---|
| space | `00100000` | line break | `00001010` |
| `/` | `00101111` | `"` | `00100010` |
| `<` | `00111100` | `>` | `00111110` |
| `{` | `01111011` | `}` | `01111101` |
| `=` | `00111101` | `:` | `00111010` |
| `,` | `00101100` | `.` | `00101110` |

Non-English characters (`ä`, `€`, `🦄`) are several bytes in UTF-8. You're on your own there. Or see
below.

---

## Noob Mode: `./artisan encode`

Can't type `01110000` from memory yet? No shame. (Some shame.) The framework comes with its own
translator. Write normal text, and let the machine translate it into machine:

```bash
# a view
echo '<h1>Hi</h1>' | ./artisan encode > resources/views/hi.bin

# a whole HTML file
./artisan encode < my-page.html > resources/views/my-page.bin

# append a route, no need to touch the rest of the file
echo "GET /hi hi" | ./artisan encode >> routes/web.bin
```

To read binary (also cheating):

```bash
./artisan decode < routes/web.bin
```

To edit an existing file:

```bash
./artisan decode < routes/web.bin > web.txt
nano web.txt
./artisan encode < web.txt > routes/web.bin && rm web.txt
```

Delete the `.txt` afterwards. If anyone sees human-readable source in your repo, it's over.

---

## Building an application

### Routes

`routes/web.bin` holds one route per line: `METHOD PATH VIEW`. Spaces between the parts can be
as wide as you like. Lines starting with `#` are comments (yes, a binary comment).

```
# METHOD  PATH               VIEW
GET       /                  welcome
GET       /hello/{name}      hello
GET       /api/answer        answer.json
GET       /api/users/{id}    user.json
```

The first route that matches wins. If nothing matches, the user gets a 404.

Check what's registered:

```console
$ ./artisan route:list

  GET     / ................................................ welcome
  GET     /hello/{name} .................................... hello
  GET     /api/answer ...................................... answer.json
  GET     /api/users/{id} .................................. user.json

  Showing [4] routes
```

### Views

The view `hello` lives in `resources/views/hello.bin`. Subfolders work: the view
`errors/404` is `resources/views/errors/404.bin`.

### Route parameters

A `{name}` in the path captures that part of the URL. Use it in the view with `{{ name }}`:

```
GET /hello/{name} hello
```

```html
<h1>Hello, {{ name }}!</h1>
```

`/hello/Taylor` shows **Hello, Taylor!**. Values are HTML-escaped automatically, so
`/hello/<script>` is harmless. Up to 8 parameters per route; unknown ones print nothing.

### JSON APIs

If the view name ends in `.json`, the response is sent as `application/json`:

```
GET /api/users/{id} user.json
```

```json
{"id": "{{ id }}", "name": "User {{ id }}"}
```

### 404 page

Edit `resources/views/errors/404.bin`. Delete it and you get a built-in one.

### Errors

A route that points to a missing view, or a `.bin` file with anything other than `0` and `1` in
it, gives a `500`. Check your bits.

### Every response comes with

```
X-Powered-By: 01001100 01100001 01110010 01100001 01110110 01100101 01101100
```

---

## Artisan commands

```console
$ ./artisan
  about            Display basic information about your application
  decode           Translate machine to human   (stdin 0/1 -> stdout)
  encode           Translate human to machine   (stdin -> stdout 0/1)
  inspire          Display an inspiring quote
  make:controller  Create a new controller class
  make:model       Create a new Eloquent model class
  migrate          Run the database migrations
  route:list       List all registered routes
  serve            Serve the application  (./artisan serve [port])
  source           View the framework source code
```

`make:controller`, `make:model` and `migrate` exist. Try them.

### Reading the framework source

The framework is open source. Here's the source:

```console
$ ./artisan source
01111111 01000101 01001100 01000110 00000010 00000001 00000001 00000000
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
...
```

Contributions are welcome. Please keep them binary.

---

## What you cannot build

Laravel Binary is for websites and APIs that show things. It is not for websites that *do* things.

- **No logic:** no `if`, no loops. A view is a page with some blanks filled in.
- **No forms:** request bodies are ignored. You can route `POST`, but you can't read what was posted.
- **No database, sessions or auth.** Your data is already binary.
- **No controllers.** Controllers are a middleman.
- **One request at a time.** Zero race conditions.
- **`%20` in URLs isn't decoded**, and files can be at most 1 MB (of bits).
- **Only x86-64 Linux.**

## FAQ

**Is this production ready?** `01101110 01101111`

**Why not hex?** Hex is binary for people who gave up.

**How do I report a bug?** Send the exact bit. We'll flip it.

**How much memory does it use?** About 2 MB, always. `malloc` is a middleman.

**Can I run this on ARM?** Different CPU, different binary. This is a feature.

## Part of the movement

Proudly following [Laravel for COBOL](https://github.com/pihedy/laravel-cobol),
[Laravel Smiley](https://github.com/pihedy/laravel-smiley),
[Laravel HolyC](https://github.com/parablesoft/laravel-holyc) and friends in the collection of
[Laravel ports nobody asked for](https://github.com/pihedy/laravel-for-laravel-ports).

> Parody project. Not affiliated with Laravel, Laravel LLC or Taylor Otwell. Laravel is a trademark
> of Laravel LLC.

## License

MIT, or in the framework's native tongue: `01001101 01001001 01010100`.
