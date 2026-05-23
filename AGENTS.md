# AGENTS.md

## Cursor Cloud specific instructions

### Stack overview
This is **Alpha Blog**, a Ruby on Rails 4.2.5 blog application using SQLite3, Bootstrap 3, and bcrypt for authentication. There is no external service dependency — just Rails + SQLite.

### Ruby version
Rails 4.2.5 requires **Ruby 2.3.x** (installed via rbenv at `~/.rbenv/versions/2.3.8`). Ruby 2.4+ introduces `Fixnum`/`Bignum` → `Integer` unification that causes `SystemStackError: stack level too deep` in `activesupport-4.2.5/core_ext/numeric/conversions.rb`. Do NOT use Ruby 2.4 or newer.

### Bundler version
Rails 4.2.5 requires `bundler >= 1.3.0, < 2.0`. Use `bundle _1.17.3_` to invoke the correct version.

### Database setup
Use `db:schema:load` (NOT `db:migrate`) to create the database. The migration `20190228175037_create_users.rb` has a typo (`usrname` instead of `username`), but the committed `db/schema.rb` has the correct column name. Running `db:migrate` from scratch will create the wrong column.

### Running the app
```bash
export PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"
eval "$(rbenv init - bash)"
cd /workspace
bundle _1.17.3_ exec rails server -b 0.0.0.0 -p 3000
```

### Running tests
```bash
bundle _1.17.3_ exec rake test
```
Note: The test suite has no actual test files written — the framework runs but produces no output.

### Key gotchas
- The `bcrypt` gem 3.1.11 (original lockfile) builds a corrupted native extension on this platform. The lockfile has been updated to `bcrypt 3.1.22` which works correctly.
- rbenv is configured in `~/.bashrc`. New shell sessions automatically have the correct Ruby on PATH.
- Node.js (for ExecJS / asset pipeline) is provided by nvm and is already available.
