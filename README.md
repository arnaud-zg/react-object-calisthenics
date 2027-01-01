# Azeroth's Finest Wares

A demo shop illustrating
[Object Calisthenics](https://williamdurand.fr/2013/06/03/object-calisthenics/) in a React front
end. It's the reference implementation for
[Applying Object Calisthenics principles](https://open.substack.com/pub/arnaudzg/p/applying-object-calisthenics-principles?r=iih51&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true),
an article about keeping objects small, immutable, and well named so a codebase stays cheap to
change.

**Live demo:** <https://arnaud-zg.github.io/react-object-calisthenics/>

## What's here

A Warcraft themed shop where the domain layer does all the real work and the UI is only a consumer
of it: an immutable `Cart`, value objects instead of primitives, a first-class collection instead of
a raw array, and a `Product` that hides its own data behind behavior. English and French,
prerendered for search engines, covered by a testing trophy.

```mermaid
flowchart LR
  subgraph UI["src/ui"]
    ShoppingCart --> ProductCard
  end
  subgraph Domain["src/domain"]
    Cart --> CartItems
    Cart --> CourierPolicy
    Cart --> TaxPolicy
  end
  UI -->|reads and calls| Domain
  Config["src/config"] -->|numbers, not magic values| Domain
  Catalog["src/data/products.ts"] -->|Product instances| UI
```

## Object Calisthenics, applied

| Rule                                 | Where                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------- |
| One level of indentation per method  | early returns throughout `src/domain`                                              |
| Max ~50 lines per class              | `Cart`, `CartItem`, `CartItems`                                                    |
| Wrap primitives                      | `Money`, `Quantity`, `ProductId`, `ProductName`                                    |
| First-class collections              | `CartItems` wraps the cart's `CartItem[]`                                          |
| One dot per line (Law of Demeter)    | `Cart.increaseQuantity(itemId)`, never a `Product` pulled back out of a `CartItem` |
| No getters/setters unless necessary  | `CartItem.id()`/`name()`/`quantity()` exist, `getProduct()` doesn't                |
| No `else`                            | grep the repo                                                                      |
| Small, single-responsibility classes | one reason to change, one file                                                     |

Full write-up, with the TDD history behind two of these rules, in
[CONTRIBUTING.md](./CONTRIBUTING.md#object-calisthenics). For how these rules actually reshape the
code, and how an immutable domain class becomes React state, see
[docs/architecture.md](./docs/architecture.md).

## Adding an item to the cart

```mermaid
sequenceDiagram
  participant UI as ShoppingCart
  participant Cart
  participant Items as CartItems
  participant Policy as CourierPolicy / TaxPolicy

  UI->>Cart: addItem(product)
  Cart->>Items: addOrIncrement(product)
  Items-->>Cart: new CartItems
  Cart-->>UI: new Cart
  UI->>Cart: calculateTotal()
  Cart->>Policy: calculate(subtotal)
  Policy-->>Cart: courier fee, tax
  Cart-->>UI: total
```

`Cart` and `CartItems` are immutable: every mutation returns a new instance instead of changing
state in place, which is what lets `useImmutableInstance` treat the cart like any other piece of
React state.

## i18n

Locale is derived from the URL, not from a switcher's local state: `/` and `/shopping-cart` are
English, `/fr/` and `/fr/shopping-cart` are French. `src/i18n/` holds a `Locale` type, a
`LocaleProvider`/`useTranslations()` pair, and one message catalog per language
(`src/i18n/messages/en.ts`, `fr.ts`). `fr.ts` is type-checked against `en.ts`'s shape, so a missing
translation is a compile error, not something a user finds first.

## SEO and prerendering

`pnpm build` runs `scripts/prerender.mjs` after the normal Vite build: it renders every route x
locale combination with `react-dom`'s `prerenderToNodeStream` against a memory-history router, and
writes real HTML into `dist/index.html`, `dist/shopping-cart/index.html`, `dist/fr/index.html`, and
`dist/fr/shopping-cart/index.html`. Each page gets its own title, description, canonical URL,
`hreflang` alternates, Open Graph and Twitter tags, and JSON-LD. A `sitemap.xml` listing all four
URLs is generated alongside them, and `main.tsx` hydrates that markup on the client instead of
replacing it.

## Project layout

```text
src/
├── app/            # Router setup, file-based routes, SSR entry point
├── config/         # Every configurable value, isolated: site, commerce, analytics, storage
├── data/           # The product catalog
├── domain/         # Cart, currency, and welcome-survey logic: no React in here
├── i18n/           # Locale, message catalogs, LocaleProvider
├── ui/             # Pages, components, and primitives
└── styles/         # Tailwind entry point
```

## Develop

```sh
nvm use        # Node 24
pnpm install
pnpm dev       # http://localhost:3000/react-object-calisthenics/
pnpm build     # type-checks, builds, then prerenders every route x locale into dist/
```

```sh
pnpm verify    # types, lint, Markdown, format and unit and integration tests
pnpm format    # fix the format; `pnpm lint:fix` for the rest
pnpm test:e2e  # Playwright smoke tests against a built dist/ (run `pnpm build` first)
```

The rules come from [`@arnaud-zg/configs`](https://www.npmjs.com/package/@arnaud-zg/configs):
ESLint, Prettier, TypeScript, remark and commitlint. `pnpm install` adds its git hooks: no commit on
`main`, staged files formatted, commit messages as `type(scope): subject`, and tests before a push.
Switching branch pulls it.

More on the testing trophy, TDD, and commit conventions in [CONTRIBUTING.md](./CONTRIBUTING.md). The
other docs are listed in [docs/](./docs/README.md).

## Analytics

[Umami](https://umami.is), added at build time only when `VITE_UMAMI_WEBSITE_ID` is set: copy
[`.env.example`](./.env.example) to `.env` to fill it. Unset, the build warns and the page carries
no analytics code. Off on the preview. GitHub Actions reads it from the repository's variables.

## Release

With [Shiplane](https://www.npmjs.com/package/shiplane), from this machine or from GitHub Actions
(`pnpm shiplane --via ci`, or Run workflow on Ship). This machine needs `gh auth login`. CI
(`.github/workflows/ci.yml`) runs only when started by hand
(`gh workflow run ci.yml --ref <branch>`); nothing deploys on a push.

```sh
pnpm changeset         # in your pull request: what changed
pnpm release           # on main: opens and merges the release PR, then ships to the preview
pnpm release promote   # ships that same version to production
```

The preview is at
[/react-object-calisthenics/__preview/](https://arnaud-zg.github.io/react-object-calisthenics/__preview/),
and production ships after it. See what would run with `pnpm shiplane --dry-run`. Each pull request
and issue a ship releases gets a comment saying where it shipped.

## License

MIT, see [LICENSE](./LICENSE).
