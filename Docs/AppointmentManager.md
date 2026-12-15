# Komponent `AppointmentManager`

Plik źródłowy: [`src/components/AppointmentManager.tsx`](../src/components/AppointmentManager.tsx)

## Rola komponentu

`AppointmentManager` jest komponentem React do rezerwowania i przeglądania
wizyt. Zawiera formularz, listę wizyt, wyszukiwanie, filtry statusu i akcje
zmiany statusu. Stan wizyt przechowuje w React, a dane zapisuje w
`localStorage` przeglądarki. Komponent nie wysyła danych do backendu ani bazy
danych.

Komponent jest używany przez:

- [`NewAppointment`](../src/pages/NewAppointment.tsx), który przekazuje
  `view="form"`;
- [`Appointments`](../src/pages/Appointments.tsx), który przekazuje
  `view="list"`.

Bez właściwości `view` domyślną wartością jest `"full"` i wyświetlane są
formularz oraz lista.

## Dane i zależności

- Typy wizyty, formularza i statusu są zdefiniowane w
  [`src/types/appointment.ts`](../src/types/appointment.ts).
- Lista lekarzy i usług pochodzi z
  [`src/data/doctors.ts`](../src/data/doctors.ts) i
  [`src/data/services.ts`](../src/data/services.ts).
- Odczyt i zapis wizyt wykonuje
  [`src/services/storageService.ts`](../src/services/storageService.ts).
- Formatowanie daty i domyślna data formularza pochodzą z
  [`src/utils/date.ts`](../src/utils/date.ts).

## Przepływ danych

1. Po zamontowaniu komponentu `useEffect` wywołuje
   `getAppointmentsFromStorage()`. Wynik trafia do stanu `appointments`.
   Jeśli w `localStorage` nie ma jeszcze danych, serwis zapisuje przykładowe
   wizyty z `src/data/appointments.ts`.
2. Wartości formularza są przechowywane w stanie `form`. Zmiana pola wywołuje
   `handleInputChange`, który aktualizuje odpowiednią wartość. Wybrany lekarz
   i usługa są wyszukiwani na podstawie ich identyfikatorów i pokazywani
   w podsumowaniu formularza.
3. Wysłanie formularza uruchamia `handleSubmit`. Funkcja zatrzymuje domyślne
   przeładowanie strony, sprawdza wymagane dane, tworzy wizytę ze statusem
   `Scheduled`, dodaje ją do stanu i zapisuje całą listę w `localStorage`.
   Następnie resetuje pola formularza i pokazuje komunikat.
4. Anulowanie wizyty zmienia jej status na `Cancelled`, aktualizuje stan
   i zapisuje nową listę w `localStorage`.
5. Lista widoczna na ekranie jest obliczana z `appointments`: najpierw działa
   filtr statusu, następnie przełącznik widoczności anulowanych, potem
   wyszukiwanie po pacjencie, lekarzu lub usłudze, a na końcu sortowanie
   według daty i godziny.
6. Liczniki zaplanowanych, zakończonych i anulowanych wizyt są obliczane
   z pełnej listy. Nie zmieniają się pod wpływem wyszukiwania ani filtrów.

## Najważniejsze funkcje

- `AppointmentManager` — utrzymuje stan i składa formularz oraz listę
  zależnie od `view`.
- `handleSubmit` — waliduje formularz, tworzy wizytę i zapisuje dane.
- `cancelAppointment` — zmienia status wizyty na anulowany.
- `deleteAppointment` — ma usuwać anulowaną wizytę.
- `renderBookingForm` i `renderAppointmentsList` — budują odpowiednie części
  interfejsu.
- `filterScheduled`, `filterCompleted`, `filterCancelled` oraz
  `sortAppointments` — przygotowują listę do wyświetlenia.

## Znane ograniczenie

`deleteAppointment` ma błąd: najpierw tworzy listę bez wskazanej wizyty,
a potem próbuje znaleźć tę wizytę w nowej liście. W rezultacie nie znajduje
obiektu; użycie `temp!.doctorId` może zakończyć się błędem w przeglądarce.
Operator `!` informuje TypeScript, że wartość ma istnieć, ale nie tworzy
obiektu w czasie działania programu. Jest to znane ćwiczenie debugowania
w projekcie.

## Możliwe kierunki refaktoryzacji

- Połączyć podobne funkcje wyszukujące lekarza i usługę, aby nie powtarzać
  `find` dla tego samego identyfikatora.
- Zastąpić trzy podobne funkcje filtrowania jedną funkcją przyjmującą status.
- Wspólną aktualizację stanu i zapisu do `localStorage` wydzielić do jednego
  miejsca, aby uniknąć powielania tej sekwencji.
- W razie dalszego rozrostu rozdzielić formularz i listę na osobne komponenty.

W `src/hooks/useAppointments.ts` jest też osobny hook do obsługi wizyt, ale
aktualne strony go nie używają. Przed rozbudową warto zdecydować, czy logika
ma pozostać w `AppointmentManager`, czy zostać przeniesiona do hooka, zamiast
utrzymywać dwa równoległe sposoby zarządzania wizytami.
