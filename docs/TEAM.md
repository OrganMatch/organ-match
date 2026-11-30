# OrganMatch - Przewodnik zespołowy

Zasady pracy, konfiguracja środowiska (Windows), workflow Gita, **kontrakt techniczny** (model danych, reguły algorytmu, API) oraz lista zadań dla każdej roli w zespole.

> ⚠️ **Projekt edukacyjny.** System działa **wyłącznie na danych syntetycznych** (generowanych w `seed.py`). Nie wolno wprowadzać prawdziwych danych pacjentów ani dawców. Reguły medyczne i progi liczbowe są uproszczone i nie nadają się do użycia klinicznego.

## Spis treści

1. [Linki](#1-linki)
2. [Zasady pracy](#2-zasady-pracy)
3. [Setup środowiska](#3-setup-środowiska)
4. [Git workflow](#4-git-workflow)
5. [Kontrakt techniczny (wspólny dla wszystkich)](#5-kontrakt-techniczny-wspólny-dla-wszystkich)
6. [Kolejność prac i zależności](#6-kolejność-prac-i-zależności)
7. [Zadania wg ról](#7-zadania-wg-ról)
8. [Poza zakresem MVP](#8-poza-zakresem-mvp)

---

## 1. Linki

| Zasób | Adres |
|---|---|
| Repozytorium GitHub | `https://github.com/OrganMatch/organ-match` |
| Frontend (Cloudflare Pages) | `https://organ-match.pages.dev` |
| API + Swagger (GCP) | `https://organmatch-api.duckdns.org/docs` |
| Baza deweloperska (Neon.tech) | `DATABASE_URL` – wysłany na prywatnym czacie zespołu |
| Baza produkcyjna (GCP) | PostgreSQL 15 w kontenerze Docker na serwerze GCP (zamknięta dla świata, dostępna tylko wewnętrznie dla API) |

> Jeśli deweloperski `DATABASE_URL` kiedykolwiek trafi do repozytorium lub na publiczny czat – natychmiast zgłoś to Osobie 1, która zresetuje hasło w Neonie.

---

## 2. Zasady pracy

1. **Zakaz pushowania bezpośrednio na `main`.** Branch `main` zawsze zawiera działającą wersję projektu. Każde zadanie robimy na osobnym branchu utworzonym z aktualnego `main`.
2. **Nazewnictwo branchy** (małe litery, bez polskich znaków i spacji):
   * `feature/short-description` – nowa funkcjonalność (np. `feature/recipients-table`)
   * `fix/short-description` – poprawka błędu (np. `fix/weight-validation-error`)
   * `test/short-description` – same testy (np. `test/matching-edge-cases`)
   * `docs/short-description` – dokumentacja
3. **Sekrety i `.env`:** hasła i adresy baz trzymamy wyłącznie w lokalnych plikach `.env`. Plik jest w `.gitignore` – nigdy nie trafia na GitHuba. W repozytorium trzymamy `.env.example` (same nazwy zmiennych, bez wartości).
4. **Każdy pracuje w swojej działce:**
   * Frontend nie uruchamia Pythona ani Dockera – korzysta z API w chmurze lub z mocków.
   * Backend nie uruchamia Reacta – testuje API przez Swagger (`/docs`), a bazę podgląda w DBeaverze.
5. **Pull Requesty i Code Review:** każda zmiana przechodzi przez Pull Request z review od Tech Leada ([EnormiE](https://github.com/enormie)).
6. **Migracje bazy tworzy tylko Osoba 2.** Pozostałe osoby nie zmieniają `models.py` samodzielnie – zmiany w modelu zgłaszają Osobie 2. Dzięki temu nie powstają konfliktujące migracje Alembica.
7. **Baza deweloperska (Neon.tech) jest wspólna.** Nie kasujemy cudzych danych ręcznie. Skrypt `seed.py` jest idempotentny (czyści i wypełnia tylko tabele projektu), więc można go wielokrotnie uruchamiać na bazie deweloperskiej. Na bazie produkcyjnej (GCP) uruchamia go wyłącznie Osoba 1, np. tuż przed demo (patrz sekcja 7).
8. **Zmiana kontraktu (sekcja 5) wymaga ustalenia w zespole** – aktualizujemy ją osobnym PR-em `docs/...`, zanim ktokolwiek zacznie kodować pod nową wersję.

---

## 3. Setup środowiska

### 3.1. Dla wszystkich

* **Visual Studio Code**
* **Git for Windows** (instalacja domyślna)
* Przed pierwszym commitem sprawdź, że `.gitignore` zawiera: `.env`, `venv/`, `node_modules/`, `__pycache__/`.

### 3.2. Backend / Baza (Osoba 2) i Algorytmy (Osoba 3)

1. Zainstaluj **Python 3.11+** – na pierwszym ekranie instalatora zaznacz **„Add Python to PATH”**.
2. Zainstaluj **DBeaver** (podgląd tabel w PostgreSQL).
3. Sklonuj repo i przygotuj środowisko:
   ```bash
   git clone https://github.com/OrganMatch/organ-match.git
   cd organ-match/backend
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
   > Jeśli PowerShell blokuje aktywację `venv`, uruchom jednorazowo:
   > `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
4. W `backend/` utwórz plik `.env`:
   ```text
   DATABASE_URL=postgresql://...link_z_czatu...
   ```
5. Uruchom serwer lokalnie:
   ```bash
   uvicorn main:app --reload
   ```
6. Otwórz `http://localhost:8000/docs` – tu testujesz swoje endpointy.
7. Testy (głównie Osoba 3): `pytest` uruchamiany w `backend/` z aktywnym `venv`. Testy silnika dopasowującego **nie mogą wymagać połączenia z bazą**.

### 3.3. Frontend (Osoba 4)

1. Zainstaluj **Node.js (LTS)**.
2. Sklonuj repo i zainstaluj zależności:
   ```bash
   git clone https://github.com/OrganMatch/organ-match.git
   cd organ-match/frontend
   npm install
   ```
3. W `frontend/` utwórz plik `.env`:
   ```text
   VITE_API_URL=https://organmatch-api.duckdns.org
   ```
4. Uruchom aplikację lokalnie:
   ```bash
   npm run dev
   ```
5. Otwórz `http://localhost:5173`.

> **Uwaga:** API na GCP działa na kodzie z `main`. Nowe endpointy będą tam dostępne dopiero po merge'u i wdrożeniu przez Osobę 1. Do tego czasu frontend pracuje na mockach zgodnych z kontraktem (sekcja 5.6).

### 3.4. Tech Lead / DevOps (Osoba 1)

Infrastruktura (GCP z Docker Compose: PostgreSQL + FastAPI + Caddy, DuckDNS, Cloudflare Pages, Neon.tech dla devu) jest już postawiona.

* **Backend (aktualizacja na GCP po merge do `main`):**
  ```bash
  cd organ-match && git pull && sudo docker compose up -d --build
  ```
* **Migracje na produkcji:** po wdrożeniu nowych modeli uruchom migrację wewnątrz kontenera backendu:
  ```bash
  sudo docker compose exec backend alembic upgrade head
  ```
* **Frontend:** Cloudflare Pages buduje się i wdraża automatycznie po każdym merge do `main`.

---

## 4. Git workflow

### 4.1. Start nowego zadania

Zawsze zaczynaj od aktualnego `main`:

```bash
git checkout main
git pull origin main
git checkout -b feature/task-name
```

Przydatne komendy:

```bash
git branch                 # na którym branchu jestem (aktywny oznaczony *)
git status                 # co zmieniłem
git checkout branch-name   # przełączenie na inny branch
```

> Git nie pozwoli zmienić brancha przy niezapisanych zmianach. Najpierw zrób commit (np. `git commit -m "WIP: save changes"`).

### 4.2. Zakończenie zadania (checklist)

1. **Przetestuj lokalnie** – aplikacja się uruchamia, brak błędów w konsoli, `pytest` przechodzi (backend).
2. **Sprawdź zmiany:**
   ```bash
   git status
   ```
   Na liście nie może być `.env`, `node_modules` ani `venv`.
3. **Commit:**
   ```bash
   git add .
   git commit -m "Short, clear description of the change"
   ```
4. **Zaktualizuj się o najnowszy `main`** (mniej konfliktów):
   ```bash
   git fetch origin
   git merge origin/main
   ```
   Przy konfliktach rozwiąż je w VS Code i zrób nowy commit.
5. **Push:**
   ```bash
   git push -u origin feature/task-name
   ```
   Kolejne pushe na tym branchu: samo `git push`.
6. **Otwórz Pull Request:**
   * Na GitHubie kliknij żółty przycisk **Compare & pull request** (lub: *Pull requests* $\to$ *New pull request*).
   * Base: `main`, compare: Twój branch.
   * W opisie napisz krótko, co zostało zrobione i jak to przetestować.
   * Dodaj [EnormiE](https://github.com/enormie) jako **Reviewera**.
7. **Po zmergowaniu PR-a** wróć na `main` i zacznij kolejne zadanie:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/next-task
   ```

---

## 5. Kontrakt techniczny (wspólny dla wszystkich)

Ta sekcja jest **jedynym źródłem prawdy** dla modelu danych, reguł algorytmu i kształtu API. Osoby 2, 3 i 4 pracują równolegle, więc muszą trzymać się tych samych nazw i formatów.

### 5.1. Słowniki (enumy) i formaty

| Pojęcie | Wartości / format |
|---|---|
| Grupa krwi | `O`, `A`, `B`, `AB` (czynnik Rh pomijamy w MVP) |
| Narząd (`organ`) | `heart`, `lungs`, `liver`, `kidney` |
| Pilność (`urgency_level`) | liczba $1\text{--}5$, **$5$ = najbardziej pilny** |
| Profil HLA | JSON: `{"A": ["A2","A24"], "B": ["B7","B44"], "DR": ["DR1","DR4"]}` – po 2 antygeny na locus (6 łącznie) |
| Niedopuszczalne antygeny biorcy | JSON (lista): np. `["A24","B44"]` (antygeny dawcy, przeciwko którym biorca ma przeciwciała) |
| Status biorcy | `waiting`, `matched`, `transplanted`, `removed` |
| Status dopasowania | `proposed`, `accepted`, `rejected`, `transplanted` |
| Kody ostrzeżeń (`warnings`) | `high_pra_physical_crossmatch_required`, `beyond_recommended_ischemia_window` |

Wszystkie czasy w bazie i API: **UTC, format ISO 8601**. Nazwy pól: angielski `snake_case`.

### 5.2. Model danych (3 tabele MVP)

**`patients`** (biorcy)

| Pole | Typ | Uwagi |
|---|---|---|
| `id` | PK | |
| `name` | text | tylko dane syntetyczne |
| `blood_type` | enum | `O`, `A`, `B`, `AB` |
| `organ_needed` | enum | jeden narząd na biorcę |
| `urgency_level` | int ($1\text{--}5$) | |
| `waiting_since` | timestamp | |
| `weight` (kg), `height` (cm) | float | $> 0$ |
| `hla_profile` | JSON | format z 5.1 |
| `pra_level` | int ($0\text{--}100$) | |
| `unacceptable_antigens` | JSON (lista) | wejście do wirtualnego cross-matchu |
| `hospital_location` | text | miasto ze słownika w `matching_config.py` (5.4); nieznane miasto → `422` |
| `status` | enum | domyślnie `waiting` |

**`donors`** (dawcy)

| Pole | Typ | Uwagi |
|---|---|---|
| `id` | PK | |
| `blood_type` | enum | `O`, `A`, `B`, `AB` |
| `available_organs` | JSON (lista) | np. `["heart", "kidney"]`; w MVP każdy narząd (także nerka) liczony jest jako jedna sztuka |
| `hospital_location` | text | miasto szpitala dawcy (start transportu), ze słownika (5.4) |
| `weight` (kg), `height` (cm) | float | $> 0$ |
| `hla_profile` | JSON | format z 5.1 |
| `clamp_time` | timestamp | moment pobrania narządu – **od niego liczymy czas niedokrwienia**; jeśli nie podano przy dodawaniu dawcy, backend ustawia bieżący czas |

**`matches`** (historia i proces dopasowań)

| Pole | Typ | Uwagi |
|---|---|---|
| `id` | PK | |
| `donor_id` | FK $\to$ `donors` | |
| `patient_id` | FK $\to$ `patients` | |
| `organ` | enum | którego narządu dawcy dotyczy propozycja |
| `match_score` | float ($0\text{--}100$) | |
| `hla_mismatch_score` | int ($0\text{--}6$) | liczba niezgodności |
| `transport_minutes` | int | |
| `score_breakdown` | JSON | rozbicie punktacji (5.6) |
| `warnings` | JSON (lista) | np. `["high_pra_physical_crossmatch_required"]` |
| `status` | enum | domyślnie `proposed` |
| `rejection_reason` | text, null | wymagany przy zmianie na `rejected` |
| `created_at` | timestamp | |

### 5.3. Reguły silnika dopasowującego (Matching Engine v2)

Wszystkie progi, wagi i współrzędne miast leżą w jednym pliku `backend/matching_config.py`.

**Wejście:** dawca + wskazany narząd z `available_organs` + lista biorców. **Wyjście:** posortowana lista Top 10 kwalifikujących się biorców z rozbiciem punktacji (może być krótsza niż 10 lub pusta – frontend pokazuje wtedy komunikat o braku kwalifikujących się biorców).

**Krok 1 – filtry twarde (kolejno, pierwszy fail wyklucza):**

1. Status biorcy = `waiting`.
2. `organ_needed` = aktualnie rozpatrywany narząd dawcy.
3. Zgodność ABO (dawca $\to$ biorca):

   | Grupa dawcy | Dopuszczalne grupy biorcy |
   |---|---|
   | O | O, A, B, AB |
   | A | A, AB |
   | B | B, AB |
   | AB | AB |

4. **Wirtualny cross-match (PRA):** wykluczamy biorcę, jeśli którykolwiek antygen z `hla_profile` dawcy występuje w `unacceptable_antigens` biorcy. Sam wysoki `pra_level` ($\ge 80$) **nie wyklucza**, ale dodaje ostrzeżenie `high_pra_physical_crossmatch_required`.
5. **Gabaryty** – stosunek $\frac{\text{weight}_{\text{dawcy}}}{\text{weight}_{\text{biorcy}}}$:
   * domyślnie: $[0.80, 1.20]$ ($\pm 20\%$),
   * serce i płuca: $[0.85, 1.15]$ ($\pm 15\%$), dodatkowo dla płuc stosunek wzrostów $\frac{\text{height}_{\text{dawcy}}}{\text{height}_{\text{biorcy}}} \in [0.90, 1.10]$ ($\pm 10\%$).
   * wynik kontroli trafia do `score_breakdown.weight_check` (`ok`, `ratio`, a dla płuc także `height_ratio`).
6. **Okno niedokrwienia:** $\text{elapsed} + \text{transport} + \text{prep} \le \text{okno}_{\max}$, gdzie:
   * $\text{elapsed}$ = czas od `clamp_time` do teraz,
   * $\text{transport}$ = estymowany czas transportu (5.4),
   * $\text{prep}$ = stały czas przygotowania (domyślnie $60$ min),
   * wszystkie wartości liczymy w **minutach** (okno z tabeli poniżej × 60).

   | Narząd | Okno zalecane | Okno maksymalne |
   |---|---|---|
   | `heart` | 4 h | 6 h |
   | `lungs` | 4 h | 8 h |
   | `liver` | 8 h | 12 h |
   | `kidney` | 24 h | 36 h |

   Przekroczenie okna zalecanego (ale nie maksymalnego) dodaje ostrzeżenie `beyond_recommended_ischemia_window`.

**Krok 2 – HLA:** liczba niezgodności ($\text{mismatches} \in [0, 6]$) to liczba antygenów dawcy (2$\times$A, 2$\times$B, 2$\times$DR), których brak w profilu biorcy na tym samym locus. Brakujący locus liczymy konserwatywnie jako 2 niezgodności.

**Krok 3 – ranking ($0\text{--}100\%$):** każde kryterium normalizujemy do przedziału $[0, 1]$:

| Kryterium | Normalizacja (wynik $0\text{--}1$) | Waga |
|---|---|---|
| Pilność | $\frac{\text{urgency\_level} - 1}{4}$ | $40\%$ |
| Zgodność HLA | $1 - \frac{\text{mismatches}}{6}$ | $30\%$ |
| Czas oczekiwania | $\min\left(\frac{\text{dni\_oczekiwania}}{1825}, 1\right)$ (limit 5 lat) | $20\%$ |
| Logistyka | $\max\left(0, \frac{\text{okno}_{\max} - \text{elapsed} - \text{transport} - \text{prep}}{\text{okno}_{\max}}\right)$ | $10\%$ |

$$\text{match\_score} = 100 \times (0.40 \cdot \text{pilność} + 0.30 \cdot \text{HLA} + 0.20 \cdot \text{oczekiwanie} + 0.10 \cdot \text{logistyka})$$

Remisy rozstrzygamy kolejno: identyczna grupa ABO $\to$ wyższa pilność $\to$ dłuższy czas oczekiwania.

### 5.4. Estymacja czasu transportu

* W `matching_config.py` trzymamy stały słownik głównych miast/ośrodków w Polsce ze współrzędnymi `(lat, lon)` (np. Warszawa, Kraków, Gdańsk, Wrocław, Poznań, Katowice, Łódź, Szczecin, Lublin). Lista miast jest udostępniana frontendowi przez `GET /locations`.
* Odległość liczymy wzorem Haversine'a między `hospital_location` dawcy i biorcy.
* Prędkość: $80\text{ km/h}$ drogowo; powyżej $300\text{ km}$ zakładamy lot ze średnią $400\text{ km/h}$.
* Stały narzut na przekazanie i załadunek: $30\text{ min}$.

### 5.5. Przepływ statusów (Workflow MVP)

Dozwolone przejścia statusu dopasowania (`PATCH /matches/{id}/status`):
* `proposed` $\to$ `accepted` (zmienia status biorcy na `matched`)
* `proposed` $\to$ `rejected` (wymaga podania `rejection_reason`; status biorcy pozostaje `waiting`)
* `accepted` $\to$ `rejected` (anulowanie pomyłkowej akceptacji; wymaga `rejection_reason`; **cofa status biorcy z `matched` na `waiting`**, a narząd można znów zaakceptować dla innej pozycji `proposed`)
* `accepted` $\to$ `transplanted` (zmienia status biorcy na `transplanted`; `transplanted` jest stanem końcowym – nie ma z niego powrotu)

Każde inne przejście zwraca HTTP `409 Conflict`. Dodatkowe reguły:

* Po uruchomieniu dopasowania **cała lista Top 10 ma status `proposed`** – to lista rankingowa, rozpatrywana od najwyższego `match_score`. „Kolejnego” biorcę po odrzuceniu wskazuje frontend (następny `proposed` na liście); backend niczego nie proponuje automatycznie.
* `409` także wtedy, gdy: dla tego samego (`donor_id`, `organ`) istnieje już dopasowanie `accepted` lub `transplanted`, albo biorca ma status inny niż `waiting` (np. jest już `matched`).
* **Ponowne uruchomienie `POST /donors/{id}/match`:** dla każdego narządu usuwa dotychczasowe wiersze `proposed` tego dawcy i narządu i tworzy nową listę, pomijając biorców z `rejected` dla tej pary dawca–narząd. Narząd, który ma już `accepted`/`transplanted`, jest pomijany (nie ma go w odpowiedzi).

### 5.6. Kształt API (kontrakt odpowiedzi)

| Metoda | Ścieżka | Opis |
|---|---|---|
| `GET` / `POST` | `/patients` | lista biorców (opcjonalne filtry `status`, `organ`; domyślnie bez statusu `removed`) / dodanie |
| `GET` / `DELETE` | `/patients/{id}` | szczegóły / soft delete (status `removed`, dozwolony tylko dla `waiting`, inaczej `409`) |
| `GET` / `POST` | `/donors` | lista dawców / dodanie dawcy |
| `GET` | `/donors/{id}` | szczegóły dawcy |
| `POST` | `/donors/{id}/match` | uruchomienie silnika dla narządów dawcy, zapis i zwrot Top 10 |
| `GET` | `/matches` | historia dopasowań (filtry: `donor_id`, `patient_id`, `status`) |
| `PATCH` | `/matches/{id}/status` | zmiana statusu (`accepted` / `rejected` / `transplanted`); `rejection_reason` wymagany przy `rejected` |
| `GET` | `/locations` | lista dostępnych miast (do list rozwijanych w formularzach) |

Walidacja (Pydantic): poprawne enumy, `urgency_level` $1\text{--}5$, `pra_level` $0\text{--}100$, dodatnia waga i wzrost, poprawny format HLA, `hospital_location` ze słownika miast, niepusta lista `available_organs`, `rejection_reason` wymagany przy `rejected`. Błędy: walidacja `422`, brak zasobu `404`, niedozwolone przejście `409`.

**Przykładowa odpowiedź `POST /donors/{id}/match`:**

```json
{
  "donor_id": 3,
  "generated_at": "2026-11-24T10:15:00Z",
  "results_by_organ": [
    {
      "organ": "heart",
      "ischemia_elapsed_minutes": 35,
      "top_matches": [
        {
          "match_id": 101,
          "status": "proposed",
          "patient": {
            "id": 7,
            "name": "Jan Testowy",
            "blood_type": "A",
            "urgency_level": 5,
            "hospital_location": "Warszawa"
          },
          "match_score": 87.4,
          "hla_mismatch_score": 2,
          "transport_minutes": 45,
          "score_breakdown": {
            "urgency": { "value": 1.0, "weight": 0.4 },
            "hla": { "value": 0.67, "weight": 0.3, "mismatches": 2 },
            "waiting": { "value": 0.55, "weight": 0.2, "days": 1004 },
            "logistics": { "value": 0.8, "weight": 0.1 },
            "weight_check": { "ok": true, "ratio": 0.97 }
          },
          "warnings": []
        }
      ]
    }
  ]
}
```

**Pozostałe kształty:**

* `GET/POST /patients`, `GET /patients/{id}`, `GET/POST /donors`, `GET /donors/{id}` – obiekty z polami z 5.2 (+ `id`), czasy w ISO 8601. `POST` zwraca utworzony obiekt (HTTP 201).
* `PATCH /matches/{id}/status` – body: `{"status": "rejected", "rejection_reason": "biorca zainfekowany"}`; odpowiedź: zaktualizowany obiekt dopasowania.
* `GET /matches` – płaska lista obiektów w kształcie elementu `top_matches`, rozszerzonych o `donor_id`, `organ`, `rejection_reason` i `created_at`. Dzięki temu frontend odtwarza panel dawcy po odświeżeniu strony (`GET /matches?donor_id=3`).
* `GET /locations` – lista nazw miast, np. `["Warszawa", "Kraków"]`.

Frontend buduje mocki (`frontend/src/mocks/*.json`) **dokładnie w tych kształtach**.

---

## 6. Kolejność prac i zależności

| Etap | Co | Kto | Wynik |
|---|---|---|---|
| 0 | Przeczytanie i akceptacja sekcji 5 | wszyscy | zamrożony kontrakt |
| 1 | Baza, modele, migracja, schematy, seed (Os. 2) · silnik na słownikach i testy (Os. 3) · layout, mocki, widoki (Os. 4) | Os. 2, 3, 4 równolegle | działające części niezależne od siebie |
| 2 | CRUD i workflow w API (Os. 2) · integracja silnika z API (Os. 2 + 3) | Os. 2, 3 | endpointy w Swaggerze |
| 3 | Merge, wdrożenie na GCP i migracja produkcyjna w Dockerze | Os. 1 | działające endpointy na GCP |
| 4 | Podpięcie frontendu pod prawdziwe API | Os. 4 | działający system |
| 5 | Testy integracyjne, CORS, seed na produkcji, przygotowanie demo | Os. 1 (z zespołem) | gotowy projekt |

Zależności blokujące:
* **Os. 4 Krok 7** (*Podpięcie pod prawdziwe API*) wymaga wdrożenia endpointów na GCP (Etap 3).
* **Os. 3 Krok 7** (*Integracja z API*) wymaga gotowych modeli i migracji od Os. 2 (Kroki 1–3).
* **Os. 2 Kroki 4, 5 i 7** (walidacja miast, `GET /locations`, seed) korzystają ze słownika miast w `matching_config.py`, który tworzy Os. 3 w Kroku 1 – Os. 3 wypycha ten plik jako pierwszy (nawet w wersji roboczej).

---

## 7. Zadania wg ról

### Osoba 1 – Tech Lead / DevOps

- [x] **Krok 1:** Założyć bazę deweloperską na **Neon.tech** i rozesłać `DATABASE_URL` osobom od backendu.
- [x] **Krok 2:** Uzupełnić sekcję 1 tego pliku i wrzucić go do repozytorium.
- [ ] **Krok 3:** Zadbać, by repo zawierało `.gitignore` oraz `.env.example` dla `backend/` i `frontend/`.
- [ ] **Krok 4:** Na bieżąco robić Code Review i mergować Pull Requesty zespołu.
- [ ] **Krok 5:** Po zmergowaniu zmian od Osób 2 i 3 wdrażać je na GCP (`git pull && sudo docker compose up -d --build`) i uruchamiać migracje na lokalnym Postgresie w Dockerze (`sudo docker compose exec backend alembic upgrade head`).
- [ ] **Krok 6:** Przed demo wypełnić bazę produkcyjną danymi testowymi: `sudo docker compose exec backend python seed.py`. Seed ustawia `clamp_time` dawców względem chwili uruchomienia, więc zrób to tuż przed pokazem (inaczej okna niedokrwienia dawców wygasną).
- [ ] **Krok 7:** Zabezpieczyć CORS w `backend/main.py` – zamienić `allow_origins=["*"]` na adres z Cloudflare Pages (`https://organ-match.pages.dev`) oraz `http://localhost:5173`.
- [ ] **Krok 8:** Przeprowadzić końcowe testy integracyjne (Front $\to$ API na GCP $\to$ PostgreSQL w Dockerze) przed oddaniem projektu.

---

### Osoba 2 – Backend i baza danych

- [ ] **Krok 1 – Połączenie z bazą:** `backend/database.py` – konfiguracja SQLAlchemy z `DATABASE_URL` wczytywanym z `.env` (`python-dotenv`).
- [ ] **Krok 2 – Modele:** `backend/models.py` z trzema tabelami z sekcji 5.2 (`patients`, `donors`, `matches`), kluczami obcymi i polami JSON.
- [ ] **Krok 3 – Migracje:** `alembic init alembic`, podpiąć pod `models.py` i wypchnąć pierwszą migrację na Neon.tech. Tylko Ty tworzysz migracje.
- [ ] **Krok 4 – Schematy walidacji:** `backend/schemas.py` (Pydantic) zgodnie z regułami z 5.6.
- [ ] **Krok 5 – CRUD biorców i dawców:** endpointy `GET/POST /patients`, `GET/DELETE /patients/{id}` (soft delete tylko dla `waiting`, lista domyślnie bez `removed`), `GET/POST /donors`, `GET /donors/{id}` oraz `GET /locations` (miasta z `matching_config.py`).
- [ ] **Krok 6 – Workflow dopasowań:** `GET /matches` (z filtrami) oraz `PATCH /matches/{id}/status` z walidacją przejść i reguł z 5.5 (HTTP 409: złe przejście, narząd już przydzielony, biorca już `matched`) i aktualizacją statusu biorcy (w tym cofnięciem `matched` → `waiting` przy `accepted` → `rejected`).
- [ ] **Krok 7 – Dane testowe (`seed.py`):** skrypt idempotentny (czyści i wypełnia tylko tabele projektu) wypełniający bazę 15–20 syntetycznymi biorcami (różne narządy, grupy krwi, PRA, HLA, miasta) i 3–4 dawcami. `clamp_time` dawców ustawiaj względem chwili uruchomienia (np. teraz minus 30–120 min), bo silnik liczy niedokrwienie do „teraz”. Uwzględnij przypadki brzegowe: rzadka grupa krwi, wysoki PRA, dawca blisko limitu okna.
- [ ] **Krok 8 – Integracja z silnikiem:** wspólnie z Osobą 3 podpiąć silnik pod `POST /donors/{id}/match` (z zasadami ponownego uruchomienia z 5.5).

---

### Osoba 3 – Algorytm dopasowujący (Matching Engine v2)

> Kroki 1–6 możesz robić całkowicie niezależnie od bazy – w plikach `backend/matching_config.py` i `backend/matching_engine.py`, na przykładowych słownikach/obiektach.

- [ ] **Krok 1 – Konfiguracja i filtry podstawowe:** `backend/matching_config.py` (okna niedokrwienia, widełki wag, macierz ABO, wagi rankingu, słownik miast ze współrzędnymi) + filtracja statusu `waiting`, narządu i zgodności ABO.
- [ ] **Krok 2 – Wirtualny cross-match (PRA):** wykluczenie biorców, u których antygen dawcy znajduje się w `unacceptable_antigens`; dodanie ostrzeżenia przy `pra_level` $\ge 80$.
- [ ] **Krok 3 – Kwalifikacja gabarytowa:** sprawdzanie widełek stosunku wagi ($\pm 20\%$, dla serca/płuc $\pm 15\%$) oraz wzrostu dla płuc ($\pm 10\%$).
- [ ] **Krok 4 – HLA mismatch, transport i okno niedokrwienia:** zliczanie niezgodności HLA (A, B, DR), liczenie czasu transportu (Haversine z 5.4) oraz sprawdzanie okna niedokrwienia (twardy limit + ostrzeżenie o oknie zalecanym).
- [ ] **Krok 5 – Ranking Score ($0\text{--}100\%$):** wyliczanie wyniku z wagami 40/30/20/10 (5.3), rozstrzyganie remisów i budowa `score_breakdown` oraz `warnings` w formacie z 5.6.
- [ ] **Krok 6 – Testy jednostkowe:** dodać `pytest` do `requirements.txt` i napisać `backend/test_matching.py` (bez bazy) sprawdzający przypadki skrajne (niezgodna grupa ABO, różnica wagi i wzrostu dla płuc, przekroczone okno niedokrwienia, pozytywny cross-match, wysoki PRA z ostrzeżeniem, remisy).
- [ ] **Krok 7 – Integracja z API (z Osobą 2):** podpiąć silnik pod `POST /donors/{id}/match`, który zapisuje wyniki Top 10 dla każdego narządu dawcy w tabeli `matches` i zwraca odpowiedź z 5.6 (z zasadami ponownego uruchomienia z 5.5).

---

### Osoba 4 – Frontend (React + TypeScript + Tailwind CSS)

> Zanim backend wystawi endpointy na GCP, buduj widoki na mockach (`src/mocks/*.json`) w **dokładnym kształcie z sekcji 5.6**.

- [ ] **Krok 1 – Konfiguracja:** zainstalować Tailwind CSS, `react-router-dom`, `axios`; skonfigurować `src/api/client.ts` z `import.meta.env.VITE_API_URL`.
- [ ] **Krok 2 – Layout i nawigacja:** szkielet aplikacji (pasek nawigacji: **Dashboard**, **Biorcy**, **Dawcy**, **Dopasowania**) oraz widoczny baner „Projekt edukacyjny – dane syntetyczne”. **Dashboard** to proste karty liczone po stronie frontendu z istniejących endpointów (liczba oczekujących wg narządu, liczba dawców, liczba dopasowań wg statusu) – bez osobnego endpointu i wykresów.
- [ ] **Krok 3 – Moduł Biorców:** tabela oczekujących (grupa krwi, narząd, pilność oznaczona kolorem, status, filtry, przycisk **Usuń** dla biorców `waiting` – soft delete) + formularz dodawania nowego biorcy (waga, wzrost, PRA, profil HLA, niedopuszczalne antygeny, miasto jako lista rozwijana z `GET /locations`).
- [ ] **Krok 4 – Moduł Dawców:** lista dawców (dostępne narządy, lokalizacja, czas od pobrania/niedokrwienia) + formularz dodawania dawcy (miasto z `GET /locations`, wybór narządów, opcjonalny `clamp_time`).
- [ ] **Krok 5 – Panel Operacyjny Dawcy (Top 10):** przycisk **„Uruchom dopasowanie (Match)”**, widok Top 10 dopasowanych biorców dla każdego narządu z rozbiciem punktacji (`match_score`, zgodność HLA, status wagi OK, czas transportu, ostrzeżenia).
- [ ] **Krok 6 – Ścieżka akceptacji:** przyciski **Akceptuj** i **Odrzuć** przy pozycjach `proposed` oraz **Przeszczep zakończony** i **Anuluj akceptację** przy pozycji `accepted` (anulowanie otwiera ten sam modal z powodem co *Odrzuć*); modal po kliknięciu *Odrzuć* wymagający wpisania powodu, po czym frontend podświetla następną pozycję `proposed` z listy. Po akceptacji pozostałe pozycje tego narządu są nieaktywne (po anulowaniu akceptacji znów aktywne), a błąd `409` pokazuj czytelnym komunikatem.
- [ ] **Krok 7 – Podpięcie pod prawdziwe API:** zastąpić mocki zapytaniami `axios` (po wdrożeniu endpointów przez Osobę 1), dodać loadery i czytelne komunikaty błędów (`422`, `404`, `409`).

---

## 8. Poza zakresem MVP

Świadomie pomijamy w pierwszej wersji (można opisać w prezentacji jako kierunki rozwoju):

* **Logowanie i role użytkowników** – w MVP API jest otwarte.
* **Wielonarządowy biorca** (np. serce + nerka jednocześnie) – jeden narząd na biorcę.
* **Osobne tabele `centers`, `donor_organs` i `audit_log`** – w MVP zastąpione słownikiem miast w konfiguracji oraz polem `available_organs` (JSON) i `organ` w tabeli `matches`.
* **Czynnik Rh**, dopasowanie wiekowe i zaawansowane indeksy kliniczne (EPTS/KDPI).
* **Fizyczny cross-match** – system jedynie ostrzega (`high_pra_physical_crossmatch_required`).
* **Rzeczywiste trasy drogowe/lotnicze** i powiadomienia e-mail/SMS.
* **Edycja rekordów** (`PUT`/`PATCH`) – biorców i dawców tylko dodajemy; biorcę można usunąć (soft delete).
* **Automatyczne proponowanie kolejnego biorcy** i statusy `candidate`/`cancelled` – w MVP cała lista Top 10 ma status `proposed`, a następnego kandydata wskazuje frontend.
* **Osobny endpoint statystyk i wykresy** – Dashboard liczy proste liczby po stronie frontendu.
* **Dwie nerki jako osobne narządy** i **czas stwierdzenia zgonu** (`declared_at`) – niepotrzebne silnikowi, który liczy od `clamp_time`.
