# Intrusively Maternal

Landing page for **Intrusively Maternal**, served with GitHub Pages from the `main` branch root:

https://dylanpolk-ai.github.io/intrusively-maternal/

## Editing the links

Open `index.html`. The **CONFIG** block at the top holds the Instagram handle, X handle, and contact email:

```js
window.IM_LINKS = {
  instagram: "", // TODO: Instagram handle
  x: "",         // TODO: X handle
  email: ""      // TODO: contact email
};
```

Put the handle (no `@`) or email address between the quotes. A button left empty stays "Coming soon"; once it has a value it turns into a working link.

## Pointing intrusivelymaternal.com here later

1. Add a file named `CNAME` to the repo root whose only contents are `intrusivelymaternal.com`.
2. In Porkbun → Domain Management → `intrusivelymaternal.com` → DNS Records, add:
   - `ALIAS` · host blank (`@`) · answer `dylanpolk-ai.github.io`
   - `CNAME` · host `www` · answer `dylanpolk-ai.github.io`
   - (If you skip ALIAS, use four `A` records on `@` instead: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.)
3. In GitHub → repo **Settings → Pages → Custom domain**, enter `intrusivelymaternal.com`, save, and once the DNS check passes turn on **Enforce HTTPS**.
