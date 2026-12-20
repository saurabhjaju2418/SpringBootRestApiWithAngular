# Roadmap - SpringBootRestApiWithAngular (Car Catalog)

**Status: Building (modernised full-stack CRUD demo)** - 2026-12-20.

## In plain English
A small full-stack demo: an Angular screen lists cars, a Spring Boot API
stores them. Add, edit, delete a car name - and see the frontend and backend
talk to each other cleanly. It proves the Angular + Spring Boot wiring; it is
not a real car marketplace.

## Where it is today (honest, from the local clone + README)
- Client: Angular 22 standalone components, signals, typed HTTP services,
  TypeScript 6, RxJS 7, Vitest, pnpm. Car model is just `{ id?, name }`.
- Server: Spring Boot 4.1, Java 17, JPA, Bean Validation, Maven, H2 for local
  dev, Actuator health. `Car` entity: generated id + `name` (`@NotBlank`,
  max 120 chars). CRUD at `/api/cars`, health at `/actuator/health`.
- Angular dev server proxies `/api` to `http://localhost:8080`.
- README migration notes: replaces Angular 5/CLI 1/Karma/Protractor +
  Spring Boot 2/Java 8; obsolete hard-coded Okta config removed. Auth should
  return only as environment-specific OIDC if deployed beyond a demo.
- Verify before claiming: `./mvnw verify` and client build/test from a clean
  clone. No CI result is claimed in this draft.

## Phase 1 - Prototype scaffold (this folder)
- [x] `phase1/index.html`: working dummy demo, no backend, no network.
  Car list with search, add / edit / delete (delete separated + confirmed),
  validation mirroring the server rules (name required, max 120 chars).
  Clearly labelled dummy - it does not call `/api/cars`.
- [ ] Saurabh tries the demo; decide if Car stays name-only or grows fields
  (make/model/year) in Phase 2 - that is a product choice, not assumed here.
- Acceptance: CRUD flow is obvious in 1 minute; empty state guides the first add.

## Phase 2 - Make the real stack solid
- [ ] Clean-clone verify: server `./mvnw verify`, client frozen-lockfile
  install + build + tests; CI green on both.
- [ ] API contract documented (OpenAPI), consistent error responses the Angular
  UI shows as fix-it messages; loading/empty/error states in the UI.
- [ ] Full i18n string coverage (picker, English default) + Day/System/Dark.
- [ ] H2 stays local-only; document how a real database would be configured
  via environment variables (no secrets in the repo).

## Phase 3 - Grow only if wanted
- [ ] Richer Car fields + pagination/search server-side, with migration notes.
- [ ] OIDC auth (environment-specific) only if deployed beyond demo; never
  hard-code identity-provider config again.
- [ ] Docker Compose one-command full-stack run.

## Phase 4 - Ship v1.0
- [ ] Seeded demo data, README screenshot/GIF, honest status label.
- [ ] Zero-spend demo hosting only after approval to publish; tag v1.0.

## Standing rules that apply to every phase
- **Plain English first** in README/docs; technical detail second.
- **No language barrier:** mother-tongue picker, English default, never auto-switch
  from device locale. Phase 1 demo ships English/Hindi/Arabic (RTL) for the shell;
  full string coverage is a Phase 2 task, tracked openly.
- **Themes:** Day (current, preserved) / System / Dark.
- **UX:** primary button in a consistent place; labels above fields; errors explain
  the fix; scroll preserved on back; progress shown in multi-step flows; selected
  state never by colour alone; destructive actions separated from save/continue;
  empty states guide the next step; disabled buttons say why; readable line lengths.
- **UI:** no decorative gradients/glows (neutral `#f4f5f8`/white, one dark accent);
  Lucide-style line icons only, no emoji icons; no cards inside cards; no looping
  animations (150-250ms ease-out on user action only).
- **Zero spend:** free tiers only; any spend needs Saurabh's explicit approval first.
- **Honest status:** Raw / Building / Shipped / Live mean exactly that. Checkboxes
  move only for merged, tested, demoable work.
- **Approval gate:** this scaffold is local only. Nothing is pushed or published
  until Saurabh approves; group everything that fits into one approval / one commit
  with an informative message.
