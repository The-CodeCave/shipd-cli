# Static websites from bucket folders

A root folder of an `x-managed: s3` bucket can be served as a static website
on the project's own custom domains. Shipd runs the web server; no container
of yours serves the files. Needs a CLI and worker released with bucket
websites: an older one refuses the form below with
`UNSUPPORTED_MANAGED_ENGINE`. Upgrade the CLI; do not rewrite the form.

## Declare

Use the mapping form of `x-managed` on the bucket service:

```yaml
services:
  sites:
    x-managed:
      engine: s3
      websites:
        shop:
          domains: [www.shop.example.com, shop.example.com]
          error: 404.html
        app:
          domains: [app.example.com]
          spa: true
        docs:
          domains: [docs.example.com]
          index: start.html
```

- The mapping takes exactly `engine` and `websites`; each website exactly
  `domains`, `index`, `error` and `spa`. `x-size` stays where it was.
- A folder is one root folder: lowercase letters, digits, `-` and `_`,
  starting with a letter or digit, at most 63 bytes. No `/`, `.`, uppercase.
  Quote a name YAML would read as a number.
- `domains`: 1–16 exact hostnames per website. No wildcards. A hostname may
  appear once in the whole project, across websites and every `x-domains`.
- `index` (default `index.html`) and `error`: a path inside the folder such as
  `404.html` or `errors/404.html`, no leading `/`, no `..`.
- At most 128 websites per bucket. Not on PostgreSQL. With any website
  declared, no service may be named `shipd-websites`.
- A website has no platform URL. Each needs a connected custom domain.

`shipd validate` names each mistake at its line; fix them all, then run
`shipd plan --non-interactive`.

## Publish

1. Plan and apply. The plan warns for each newly published folder that
   every object under it becomes readable without credentials. Tell the user
   before applying.
2. Upload the built files into the folder, from the project folder:

   ```sh
   shipd s3 cp ./dist s3://sites/shop/ --recursive --non-interactive
   ```

   The directory's contents land under `shop/` (`./dist/index.html` becomes
   `shop/index.html`). For a large tree, or to remove stale files, use
   `shipd s3 exec --write -- aws s3 sync ./dist s3://sites/shop/ --delete`.
   Uploads go live at once; no deploy is needed for new content.
3. Connect each domain like any custom domain: `shipd domains connect
   shop.example.com`, set the DNS record it prints, complete its action, then
   plan and apply again. An unverified hostname serves nothing. Report the
   verified URL from the returned evidence, never a guessed one.

Website hostnames count toward the plan's custom-domain limit; on
`ADMISSION_LIMIT_EXCEEDED` naming the domain count, drop hosts or ask the user
to raise the plan.

## What visitors get

- Only `GET` and `HEAD`; anything else is 405. Query strings are ignored.
- A path ending in `/` serves that directory's `index`. `/about` is not
  redirected to `/about/`: link to `/about/` or to the file itself.
- Missing file: a plain 404 by default; with `error`, that document with
  status 404; with `spa: true`, the site's `index` with status 200, so a
  client-side router handles the path. `spa` and `error` together are refused.
- Folders are never listed. Unknown hostnames get 404.
- Paths under `/__shipd/` are reserved; do not publish files there.
- Your own `x-amz-meta-*` object metadata is visible in responses; do not put
  anything private in it.

## Everything in a website folder is public

Any object under a published folder can be read by anyone, without
credentials, through the website and by other workloads on the same cell. Never
upload secrets, `.env` files, source maps you want private, or backups into
it. Other folders of the bucket stay private.

## Change or remove

- Edit `domains`, `index`, `error` or `spa` and plan/apply; the server's
  configuration rolls without downtime.
- Removing a website stops serving it and keeps its objects: delete them with
  `shipd s3 rm` if they should go. It is not a destructive change, and
  `shipd rollback` stays available across it.
- Deleting the whole bucket service deletes the bucket and every object, and
  needs the usual approval.

The web server is one always-on replica per project, priced as such in the
plan's cost; while it restarts on another node the websites are briefly
unavailable.
