# Uruchomienie lokalne dla programisty

## Wymagania

- Node.js `^20.19.0` lub `>=22.12.0` (wymaganie Vite 8).
- npm, instalowany razem z Node.js.

Sprawdź dostępne wersje:

```bash
node --version
npm --version
```

## Instalacja i uruchomienie

Otwórz terminal w katalogu głównym repozytorium (tam, gdzie znajduje się
`package.json`), a następnie wykonaj:

```bash
npm ci
npm run dev
```

`npm ci` instaluje wersje zależności zapisane w `package-lock.json`.
`npm run dev` uruchamia serwer deweloperski Vite. Otwórz adres `Local`
wyświetlony w terminalu — zwykle `http://localhost:5173/`. Jeśli ten port
jest zajęty, Vite może wybrać inny i pokaże jego adres.

Pozostaw terminal otwarty podczas pracy; zatrzymasz serwer skrótem `Ctrl+C`.

## Sprawdzenie kompilacji

```bash
npm run build
```

Skrypt najpierw sprawdza projekt TypeScriptem, a potem buduje pliki strony
do katalogu `dist/`.

Gotowy build można lokalnie podejrzeć poleceniami:

```bash
npm run preview
```

## Gdzie są dane

Projekt jest frontendowy: nie wymaga uruchamiania backendu ani bazy danych.
Wizyty zapisują się w `localStorage` przeglądarki pod kluczem
`medical-appointments`. Dane są lokalne dla profilu przeglądarki i adresu
strony; nie są współdzielone z innymi użytkownikami ani komputerami.

Jeśli w przeglądarce nie ma jeszcze zapisanej listy, aplikacja wczytuje
przykładowe wizyty z `src/data/appointments.ts`.

## Polecenia dostępne w projekcie

- `npm run dev` — serwer deweloperski.
- `npm run build` — sprawdzenie TypeScript i build produkcyjny.
- `npm run preview` — podgląd zbudowanej wersji.

W `package.json` nie ma obecnie osobnego skryptu testów ani lintowania.
