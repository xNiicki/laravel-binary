# Roadmap

Laravel Binary is in **early development**. Our AI agents are working hard to close the gap between announced functionality and existing functionality.

## ✅ Shipped

| Feature | Notes |
| --- | --- |
| A web server in machine code | 28 KB, no libc, one `sendmsg` per response |
| Routing | `METHOD PATH VIEW [MODEL] [MIDDLEWARE]`, `{parameters}`, redirects |
| Eloquent (binary driver) | `findOrFail`, `@foreach` over a table, `create()` from a form |
| Blade | `@extends`, `@section`, `@yield`, `@foreach`, `@csrf`, `{{ }}`, `{!! !!}` |
| Validation | `name*` in the schema means required, otherwise `422` |
| CSRF protection | session cookie + `@csrf`, `419` without both |
| API authentication | Bearer tokens from `database/tokens.bin`, `401` without one |
| Error pages | 401, 404, 405, 419, 422, 500, as HTML or JSON, each with its own signal |
| Migrations and seeders | `migrate`, `migrate:fresh --seed`, `db:seed` |
| Tests | `./01tisan test`, `./01tisan call` |
| Lint | `./01tisan lint`. Readability must be 0%, Noob Mode files are counted |
| Noob Mode badge | files made with `encode` say so on every page and API response |
| Generators | `make:view`, `make:model`, `make:test` |
| Static assets | `public/*.bin`, with a `..` jail |
| Logging | `storage/logs/laravel.log.bin`. In binary |
| Hot reload | decode cache keyed by inode, size and mtime |
| `%20` in URLs | ✅ |

## 🤖 Agent assigned

| Feature | Notes |
| --- | --- |
| Updating and deleting rows | `PUT`/`DELETE` routes with a model |
| `@if`, `@include` | Blade has more directives. We have noticed |
| Middleware chains | today there is exactly one middleware, `auth` |
| More than one request at a time | `fork()` per connection, probably |
| More validation rules | `email`, `max`, `unique`. One bit at a time |
| Redirecting back with errors | `422` is honest, but not friendly |

## 💭 Under consideration

| Feature | Notes |
| --- | --- |
| ARM64 support | Different CPU, different binary. It would be a different framework |
| Livewire | The DOM, but in binary |
| Queues | A job is a file of bits that waits. We already have those |

## 🚫 Not on the roadmap

| Feature | Why |
| --- | --- |
| Controllers | Middleman |
| A compiler | That's the whole point |
| Reading the codebase | You can't, and that's fine |
