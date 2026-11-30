# AK VOD Calendar: document de predare

Pentru AI-ul (sau omul) care preia proiectul. Starea e cea de la 30 noiembrie 2026, după PR #10 (release `v0.5.28`).
Citește întâi acest fișier, apoi `README.md` (descrierea pentru utilizator, foarte detaliată).

## 1. Ce e aplicația

O aplicație **Android TV** (merge și pe telefon, cu touch) care arată, zi de zi, ce **episoade de seriale** și ce
**filme** apar, pe ce aplicații de streaming, cu **ora României**. Proprietarul și singurul utilizator e **Radu**
(GitHub `radumariusi`). Repo: `radumariusi/ak_vod_calendar` (public).

Ideea de bază:

- serialele în curs apar doar dacă trec un prag minim de notă și voturi (IMDb prin OMDb, altfel TMDB);
- serialele noi apar doar dacă sunt pe lista celor „mult așteptate”, ca să nu apară gunoaie;
- se pot ascunde categorii întregi: anime, turcești, indiene, coreene, chinezești, telenovele, soap, reality, talk show,
  știri, documentare, copii, animație, filme TV;
- utilizatorul își bifează aplicațiile de streaming și **țara fiecăreia (RO sau US)**, pentru că pe unele folosește VPN;
  data și ora de lansare se calculează după țara aplicației, mereu afișate în ora României;
- din detalii se deschide titlul în aplicația oficială sau într-un player alternativ (DebridStream, Wuplay, Nuvio, Stremio).

## 2. Reguli permanente (de la Radu)

1. **Vorbește cu Radu în română.** Codul, comentariile și mesajele de commit sunt în engleză; textele din UI și
   `README.md` sunt în română.
2. **Fără Trakt.** Sincronizarea se face prin **Simkl** și **WeTrakr** (ambele implementate).
3. **Toate orele sunt în ora României** (`Europe/Bucharest`). Data de lansare urmează țara setată pentru fiecare
   aplicație (RO / US).
4. **Fiecare etapă de lucru se face separat** (un fir / o sesiune / un PR); coordonarea rămâne separată.
5. **PR-urile se unesc automat** (squash merge în `main`) când CI-ul e verde și nu sunt conflicte, fără să mai întrebi.
6. **După fiecare etapă întreabă-l pe Radu dacă facem APK.**
7. **APK-ul se publică doar ca `.apk` simplu în GitHub Releases, marcat „Latest”** (nu zip, nu artefact de Actions).
   Aplicația se actualizează singură din acel release.
8. **UI nou se face cu wrapperele din `ui.touch`** (vezi secțiunea 6), ca să meargă și cu touch pe telefon.
9. **Nu pune niciodată secrete în repo** (repo-ul și APK-urile sunt publice). Vezi secțiunea 8.

## 3. Tehnologii

| Ce | Versiune / detalii |
|---|---|
| Limbaj | Kotlin 2.1.0, JDK 17 |
| Build | Gradle (wrapper în repo), AGP 8.7.3, `gradle/libs.versions.toml` |
| UI | Jetpack Compose (BOM 2024.12.01) + **Compose for TV** (`androidx.tv:tv-material` 1.0.0) |
| Rețea | OkHttp 4.12, kotlinx.serialization 1.7.3, coroutines 1.9 |
| Imagini | Coil 3 |
| Persistență | DataStore Preferences (setări, conturi Simkl / WeTrakr) |
| Fundal | WorkManager 2.10 (refresh la 3 ore, notificare zilnică) |
| Canal TV | `androidx.tvprovider` (`PreviewChannelHelper`) |
| SDK | `minSdk 26`, `targetSdk 35`, `applicationId com.ak.vodcalendar` |
| Teste | JUnit 4 + OkHttp MockWebServer, doar în modulul `core` |

Surse de date:

- **TMDB**: seriale, episoade, filme, date de lansare pe țări (tipurile 1–6), „watch providers” pe RO și US (date de la
  JustWatch), `external_ids` (IMDb, Wikidata), liste pentru „mult așteptate” (după popularitate). Cheia TMDB e
  **obligatorie** și se pune de utilizator în Setări.
- **OMDb**: nota și voturile IMDb (opțional, cheie gratuită, cache 24 h).
- **Wikidata**: id-urile titlurilor pe Netflix, Disney+, Prime, Apple TV+, Hulu (pentru linkuri spre pagina titlului).
- **Simkl** și **WeTrakr**: ce urmărește utilizatorul și ce a văzut.
- **GitHub Releases API**: verificarea de update.

## 4. Arhitectură

Două module Gradle (`settings.gradle.kts`):

### `core` (Kotlin pur, fără Android, cu teste)

`core/src/main/kotlin/com/ak/vodcalendar/core/`:

| Pachet | Rol |
|---|---|
| `model` | `AppSettings` (toate setările, cu `normalized()`), `StreamingApp` + `StreamingCatalog` (aplicațiile cunoscute, pachete, alias-uri), `Region` (RO/US), `ContentFilter` (categoriile ascunse), `CalendarEntry`, `MovieEntry`, `AlternativePlayer` |
| `tmdb` | `TmdbApi` (interfață), `TmdbHttpApi` (cheie v3 sau token v4), `CachingTmdbApi`, DTO-uri |
| `omdb` | `OmdbClient` (note IMDb) |
| `calendar` | `EpisodeCalendarRepository` (calendarul de seriale), `MovieCalendarRepository` + `MovieReleasePlanner` (clasificarea lansărilor de film) |
| `quality` | `QualityGate` (praguri de notă / voturi, regula „nou ⇒ doar dacă e anticipat”) |
| `filter` | `ContentClassifier` (anime, turcești, indiene etc., după limbă, țară, gen) |
| `anticipated` | `AnticipatedShowsSource` / `AnticipatedMoviesSource` (interfețe) + implementările TMDB |
| `time` | `ReleaseTimeResolver` (ora estimată de lansare, în ora României) |
| `launch` | `LaunchPlanner` (ce butoane de deschidere apar și cu ce intent), `ContentRefs`, `WikidataClient`, `LaunchModels` |
| `simkl` | `SimklClient` (PIN login, liste, marcaje „văzut”) |
| `wetrakr` | `WeTrakrClient` (device code login, liste) |
| `today` | `TodayDigest` (ce apare azi, pentru notificare și canal TV) |
| `update` | `UpdateChecker` (compară versiunea cu „Latest release”) |
| `settings` | `SettingsRepository` (interfață) |

Testele sunt în `core/src/test/kotlin/com/ak/vodcalendar/core/` (câte un fișier pe componentă).

### `app` (Android)

`app/src/main/kotlin/com/ak/vodcalendar/`:

- `AkApplication.kt`: `AppContainer` = **legarea manuală a dependențelor** (fără Hilt). Ține OkHttp, setările,
  câte un `CachingTmdbApi` pe cheie, OMDb, `UpdateManager`, Simkl, WeTrakr. Programează `TodayWorker` după setări.
- `MainActivity.kt`, `CrashLog.kt` (salvează ultimul crash și îl arată la pornire).
- `data/DataStoreSettingsRepository.kt`: setările în DataStore.
- `launch/ContentLauncher.kt`: execută planul de deschidere (intent după pachet, apoi după numele afișat).
- `simkl/`, `wetrakr/`: manageri + store-uri (token, ultima sincronizare, marcaje „văzut”).
- `tracking/Tracking.kt`: fațada comună Simkl + WeTrakr pentru „urmăresc” / „văzut”.
- `today/`: `TodayLoader`, `TodayNotifier`, `TodayChannel` (canalul „Azi apare”), `TodayWork` (`TodayWorker`).
- `update/UpdateManager.kt`: descarcă APK-ul din release și deschide instalarea (FileProvider, `res/xml/update_paths.xml`).
- `ui/`:
  - `AppRoot.kt`: navigare simplă cu `enum class Screen` (SERIES, MOVIES, SETTINGS) + stări pentru detalii deschise, `BackHandler`;
  - `calendar/` (seriale), `movies/` (filme + detalii film), `details/ShowScreen.kt` (pagina serialului);
  - `common/` (componente, `MonthGrid`, formatare, dialog crash, butoane Simkl);
  - `launch/` (`WatchSection` = butoanele de deschidere, `QuickPlay` = click lung pornește direct);
  - `settings/` (Setări pe categorii, inclusiv `SyncSettings`, `WeTrakrSettings`);
  - `touch/Touch.kt` (wrapperele pentru touch), `theme/`, `update/UpdateUi.kt`.

ViewModel-urile (`CalendarViewModel`, `MovieCalendarViewModel`, `SettingsViewModel`) primesc `AppContainer`.
Proiectul are aproximativ 10.000 de linii de Kotlin.

## 5. Ce s-a făcut, pe etape

Toate etapele sunt unite în `main`. Detaliile pentru utilizator sunt în `README.md`.

### Etapa 1: schelet, setări, TMDB (PR #1)
Proiectul Gradle cu `core` + `app`, setări în DataStore, client TMDB cu cache, cheia TMDB din Setări.

### Etapa 2: calendarul de seriale (PR #2)
- Vederi Zi / Săptămână (apoi și Lună, în PR #7).
- **Praguri**: serialele în curs folosesc IMDb (prin OMDb, dacă există cheie și OMDb știe serialul), altfel nota și
  voturile TMDB. Serialele noi (sezonul 1) intră doar dacă sunt „anticipate” sau trec deja pragurile. Urmărite = mereu,
  ascunse = niciodată.
- **„Mult așteptate”** (`TmdbAnticipatedSource`): top 40 premiere TMDB în următoarele 120 de zile + top 40 din ultimele
  150 de zile, după popularitate.
- **Ora de lansare** (`ReleaseTimeResolver`, marcată cu „≈”): originale de streaming la 00:00 ora Pacificului; TV/cablu
  la 21:00 în țara de origine. Dacă aplicația e chiar rețeaua serialului (sau e serial românesc pe o aplicație RO),
  apare simultan. Dacă aplicația doar licențiază serialul: pe US la difuzare + 6 h, pe RO la 12:00 ora României.
- Filtrele de categorii și „Doar aplicațiile mele”, „Arată și ce nu trece pragurile” (estompat, cu motivul).

### Etapa 3: calendarul de filme (PR #3)
- Tipuri (`MovieReleaseKind`): `STREAMING`, `DIGITAL` (închiriere / cumpărare în SUA), `CINEMA_US`, `CINEMA_RO`;
  fiecare se poate opri (`settings.movieKinds`).
- E streaming dacă lansarea TMDB de tip 4 are o notă care numește o platformă (`StreamingApp.aliases`) sau dacă filmul
  n-a rulat larg în cinema și e deja pe o platformă din catalog. Platformele cu `globalDrop` (Netflix, Disney+, Prime,
  Max, Apple, Paramount+, Hulu, Peacock) apar și pe aplicațiile RO cu data din SUA.
- Ore: streaming 00:00 Pacific, digital 00:00 Eastern, cinema doar data (`hasTime=false`).
- Praguri separate pentru filme (`movieThresholds`, implicit IMDb 6,5 / 10.000 voturi, TMDB 6,5 / 200). Filmele cu
  puține voturi intră doar dacă sunt anticipate (`TmdbAnticipatedMoviesSource`: top 60 în următoarele 180 de zile + top
  80 din ultimele 270).
- Filtru nou `TV_MOVIE`, ascuns implicit.
- **Limită cunoscută**: TMDB nu are dată pentru un film vechi care ajunge mai târziu pe o platformă, deci acelea nu
  apar în calendar.

### Etapa 4: deep linkuri și „Deschide cu…” (PR #4)
- Butoane doar pentru aplicațiile instalate care au titlul în țara setată (TMDB / JustWatch). Aplicația e găsită după
  pachet, apoi după numele afișat.
- **Niciun serviciu oficial nu permite link direct la episod**. Pagina titlului vine din Wikidata: Netflix P1874,
  Disney+ P7595/P7596, Prime P8055, Apple TV P9586/P9751, Hulu P6466/P6465. Max nu are link (formatul se schimbă).
- Playere: **Stremio** `stremio:///detail/series/{imdb}/{imdb}:S:E` (verificat în documentația Stremio, deschide
  episodul); **Nuvio** `nuvio://series/{imdb}` (verificat în `DeepLinkParser`, doar titlul; pachete `com.nuvio.tv`,
  `com.nuvio.app`); **Wuplay** (`app.wuplay.androidtv`, fork de Stremio, primește linkuri Stremio, best-effort);
  **DebridStream** (fără pachet sau link cunoscut, găsit după nume și doar pornit).
- Tabelul complet „verificat / best-effort” e în `README.md`.

### Release și update din aplicație (PR #5), corecturi (PR #6, #7)
- PR #5: workflow-ul de release și update-ul din aplicație (vezi secțiunea 7).
- PR #6: crash la deschiderea detaliilor pe Android < 13; ultimul crash se arată la pornire.
- PR #7: pagina serialului și a filmului, vederea pe lună, click lung = pornește direct, Setări pe categorii.

### Etapa 5: Simkl, notificări, canal TV (PR #8, release v0.5.21)
- **Simkl** cu PIN (`/oauth/pin`, utilizatorul scrie codul pe `simkl.com/pin`). Radu a creat o aplicație Simkl de tip
  „TV app”; **Client ID-ul ei e valoarea implicită în `app/build.gradle.kts`** (nu e secret; secretul nu se folosește
  și nu e în repo). `SIMKL_CLIENT_ID` sau câmpul din Setări îl înlocuiesc.
- Listele Simkl „Watching” / „Plan to watch” (seriale) și „Plan to watch” (filme) contează ca urmărite
  (`AppSettings.simklShows` / `simklMovies`). Marcajele „văzut” stau într-un DataStore separat „simkl”.
- **Notificări**: oprite / doar ce urmărești / plus rezumatul zilei, o dată pe zi la ora aleasă (ora României,
  implicit 09:00).
- **Canalul „Azi apare”** pe ecranul principal Android TV, refăcut la pornire și la fiecare 3 ore (`TodayWorker`).

### Suport pentru telefon (PR #9, release v0.5.24)
Vezi secțiunea 6.

### Sincronizare WeTrakr (PR #10, release v0.5.28)
- Radu a cerut WeTrakr **pe lângă** Simkl, nu în loc.
- API: `https://api.wetrakr.com`, headere `wetrakr-api-version: 1`, `wetrakr-api-key: <cheia aplicației>`, token Bearer.
  Login pe TV: `POST /oauth/device/code {client_id}`, apoi polling `POST /oauth/device/token {code, client_id}`;
  utilizatorul aprobă pe `wetrakr.com/activate`. Token de acces 7 zile, refresh 180 de zile (`POST /oauth/token/refresh`).
- Listele „watching” / „waiting” / „planning” (seriale) și „planning” (filme) contează ca urmărite.
- Specificație neoficială: github.com/allysontsoares/wetrakr-api.
- **Cheia WeTrakr implicită e încă goală** (`WETRAKR_CLIENT_ID` în `app/build.gradle.kts`). Vezi secțiunea 9.

## 6. Telefon și touch

Din PR #9, același APK e pentru TV și telefon (Radu testează pe telefon când n-are acces la TV).

- `Button`, `OutlinedButton`, `Card`, `ListItem` din TV Material 1.0.0 **ignoră tap-urile**. Folosește wrapperele cu
  aceleași nume din `com.ak.vodcalendar.ui.touch` (tap = click, apăsare lungă = click lung).
- Ecran îngust (`isCompact()`, sub 720 dp): `WrapRow` (butoanele trec pe rândul următor), filtrele ascunse sub „Filtre”,
  categoriile din Setări ca bandă sus. Pe ecran lat rămâne layoutul de TV.
- Activitatea nu e blocată pe landscape și e edge-to-edge (`safeDrawingPadding` în `AppRoot`).
- Manifestul are și `LEANBACK_LAUNCHER`, și `LAUNCHER`; `leanback` și `touchscreen` sunt `required="false"`.

**Orice ecran sau buton nou**: importă din `ui.touch` și verifică să încapă pe un telefon în portret.

## 7. Build, CI și release

### Comenzi
```bash
./gradlew :core:test            # teste unitare
./gradlew :app:assembleDebug    # APK debug
./gradlew :app:assembleRelease  # APK release
```

### Mediul cloud (important pentru un AI)
În sesiunile cloud de până acum, `dl.google.com` (Android SDK, Google Maven) și `api.themoviedb.org`,
`api.simkl.com` erau **blocate**; Maven Central și Gradle Plugin Portal mergeau. Deci:

- modulul `core` se poate testa local (un build Gradle temporar care include doar `:core`);
- modulul `app` se verifică **prin GitHub Actions** (se rulează la fiecare PR);
- clienții HTTP se testează cu MockWebServer, nu contra serviciilor reale.

### CI: `.github/workflows/android.yml`
- Rulează la `pull_request`, la `push` pe `main` și manual (`workflow_dispatch`).
- Pași: `:core:test`, `:app:assembleDebug`, `:app:assembleRelease` (pe PR semnat cu cheia de debug, ca să se prindă
  din timp un build de release stricat).
- Doar la rularea manuală: decodează cheia de semnare din secrete și publică release-ul.

### Release (cum îi dai lui Radu un APK)
1. Rulează workflow-ul **Android** manual pe `main` (Actions → Android → Run workflow, opțional textul „Ce e nou” în
   câmpul `notes`). Din cod: `gh api -X POST repos/radumariusi/ak_vod_calendar/actions/workflows/android.yml/dispatches -f ref=main -f inputs[notes]=...`.
2. Se publică un GitHub Release `v<baseVersion>.<run_number>` cu fișierul `ak-vod-calendar-<versiune>.apk`, marcat
   **Latest**. `versionCode = 100 + run_number`.
3. Trimite-i lui Radu linkul spre release (nu un artefact zip).

`baseVersion` stă în `app/build.gradle.kts` (acum `"0.5"`); crește-l când începe o etapă nouă. Ultimul release:
`v0.5.28` (20 noiembrie 2026).

### Update din aplicație
La pornire aplicația verifică „Latest release” (`UpdateChecker` / `UpdateManager`). Dacă e mai nou, apare butonul
„⬆ Actualizează la …” sus și în Setări → Actualizări. APK-ul se descarcă și se deschide instalarea Android (cu
permisiunea „Instalează aplicații necunoscute”). Update-ul se instalează doar dacă e semnat cu **aceeași cheie**.

## 8. Chei și secrete (fără valori aici)

| Ce | Unde stă | Observații |
|---|---|---|
| Cheia de semnare release | secrete de repo `SIGNING_KEYSTORE_B64` (keystore în base64) și `SIGNING_PASSWORD` (aceeași parolă pentru keystore și cheie); alias `akvod` (sau `SIGNING_KEY_ALIAS`) | Fără ele publicarea se oprește. **Nu comite niciodată keystore-ul.** O copie există în fișierele private ale proiectului (nu în repo). Local: `SIGNING_KEYSTORE_PATH` + `SIGNING_PASSWORD` în `local.properties`. |
| Cheia TMDB | o pune utilizatorul în Setări | **Nu o pune ca secret de repo**: ar ajunge în APK-ul public. Local poate sta în `local.properties` (`TMDB_API_KEY`). |
| Cheia OMDb | la fel ca TMDB (`OMDB_API_KEY`) | Opțională. |
| Simkl Client ID | implicit în `app/build.gradle.kts` | Public prin natura lui; secretul Simkl nu se folosește. |
| WeTrakr app key | `WETRAKR_CLIENT_ID`, implicit gol | Se pune în `app/build.gradle.kts` când o trimite Radu. |

`local.properties` nu e în git. Nu scrie niciodată valori de secrete în cod, commituri, PR-uri, issues sau acest fișier.

## 9. Ce e deschis / pași următori

1. **Nimic nu a fost testat pe un TV real.** Mai ales linkurile „best-effort” (Netflix, Disney+, Prime, Apple TV+,
   Hulu, Wuplay, DebridStream) și canalul „Azi apare”. Cere-i lui Radu feedback și corectează ce nu merge.
2. **Probleme de interfață**: pe 20 noiembrie Radu a spus că „mai sunt chestii de interfață” de discutat; lista nu a
   fost trimisă încă. Întreabă-l ce anume.
3. **Cheia WeTrakr**: Radu trebuie să creeze aplicația pe wetrakr.com (Setări → API) și să trimită cheia. Apoi o pui ca
   valoare implicită pentru `WETRAKR_CLIENT_ID` în `app/build.gradle.kts` (ca la Simkl) și publici un APK nou. Până
   atunci se poate pune manual în Setări → Sincronizare.
4. **Simkl și WeTrakr** au fost testate doar cu MockWebServer (API-urile erau blocate în cloud). Verifică pe dispozitiv
   login-ul, sincronizarea și marcajele „văzut”.
5. **Filmele vechi care ajung pe streaming** nu apar (TMDB nu are dată). O sursă alternativă (de ex. JustWatch „new”)
   ar rezolva, dar nu există API oficial public.
6. **`README.md` e parțial învechit**: secțiunea „Release și actualizări” încă spune `v0.4.N`, iar versiunea e `0.5.N`;
   lista de etape nu menționează telefonul și WeTrakr. De actualizat la următoarea schimbare.
7. Idei posibile (nediscutate cu Radu): Hilt în loc de `AppContainer` dacă proiectul crește; teste UI; o sursă de
   „anticipate” din Simkl în loc de TMDB (interfețele `AnticipatedShowsSource` / `AnticipatedMoviesSource` există deja
   pentru asta).

## 10. Cum lucrezi pe acest repo

1. Creează o ramură din `main`, fă modificarea, adaugă teste în `core` unde se poate.
2. Rulează `:core:test` local dacă poți; restul îl verifică CI-ul.
3. Deschide PR-ul, așteaptă CI-ul verde, apoi **squash merge** fără să mai întrebi.
4. Dacă a fost o etapă sau o funcție vizibilă pentru Radu, **întreabă-l dacă facem APK**; dacă da, rulează workflow-ul
   de release și trimite-i linkul spre release.
5. Actualizează `README.md` (în română) când se schimbă comportamentul vizibil, și acest fișier când se schimbă
   arhitectura, regulile sau lista de lucruri deschise.
