>konkurencyjny system dla [atomic-react](https://medium.com/@janelle.wg/atomic-design-pattern-how-to-structure-your-react-application-2bb4d9ca5f97)

- `public/` - pliki statyczne (favicon, robots.txt, itd.)
- `i18n` - pliki z tłumaczeniami (jeżeli statyczne, jeżeli dynamiczne np ML to  `src/i18n`)
- `src/(pages|app)` - strony aplikacji (next)
- `src/components` - globalne komponenty aplikacji (używane uniwersalnie)
- `src/styles` - style globalne aplikacji
- `src/utils` - funkcje pomocnicze
- `src/lib` - wrappery na biblioteki, żebyś unikałużywania libek bezpośrednio z kodu, ułatwia to chociażby zmiane biblioteki w przyszłości, wystawiasz tylko to czego potrzebujesz 
- `src/hooks` - globalne hooki, w tym zapytania przez `react-query`, `swc`, itd.
- `src/store` - globalne konteksty/story (`recoil`,  `localStorage`, itd.)
- `src/api` - komunikacja z backendem (nie w formie hooków więc bez `react-query`, `swc`, itd.) lub też `api routes`
- `src/features` - foldery z funkcjami aplikacji (np. `auth`, `dashboard`, itd.)
- `src/types` - globalne typy aplikacji

Każda funkcja (np. `auth`) powinna mieć swoją strukturę wewnątrz `src/features` (np. `src/features/auth`) w środku funcji może się znajdować wszystko co wypisane wyżej, tyle że per funkcja zamiast globalnie.

Wszystko powinno być eksportowane z jednego indexu w danym podfolderze np:
- `@/lib`
- `@/hooks`
- `@/features/auth`
- itd.

Pliki komponentów (lub ich subfoldery) zawsze w plikach `.tsx` oraz w `PacalCase`. Pliki zwykłe w `.ts`, nazewnictwo dowolne byle uniwersalne. (np. `mega-component.tsx`)
