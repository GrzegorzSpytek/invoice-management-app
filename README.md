# Dokumentacja projektu — Aplikacja „Faktury" (Java/Swing)

Aplikacja desktopowa do wystawiania faktur sprzedaży i zarządzania kontrahentami.
Niniejszy dokument opisuje przeznaczenie systemu, sposób jego uruchomienia, architekturę,
poszczególne warstwy kodu, wygląd i działanie interfejsu, integracje z zewnętrznymi API
oraz pełne przepływy danych „od kliknięcia do zapisu na dysku". Celem dokumentu jest
umożliwienie zrozumienia działania każdego elementu systemu bez konieczności zaglądania
do kodu źródłowego.

---

## Spis treści

1. [Wprowadzenie i przegląd projektu](#1-wprowadzenie-i-przegląd-projektu)
2. [Wymagania i uruchomienie projektu](#2-wymagania-i-uruchomienie-projektu)
3. [Architektura systemu](#3-architektura-systemu)
4. [Model danych (warstwa domenowa)](#4-model-danych-warstwa-domenowa)
5. [Warstwa trwałości (repozytoria)](#5-warstwa-trwałości-repozytoria)
6. [Warstwa logiki biznesowej (services)](#6-warstwa-logiki-biznesowej-services)
7. [Integracje z API zewnętrznymi i obsługa błędów](#7-integracje-z-api-zewnętrznymi-i-obsługa-błędów)
8. [Interfejs użytkownika (warstwa view)](#8-interfejs-użytkownika-warstwa-view)
9. [Warstwa kontrolerów (obsługa zdarzeń)](#9-warstwa-kontrolerów-obsługa-zdarzeń)
10. [Narzędzia pomocnicze, enumy i konfiguracja pól](#10-narzędzia-pomocnicze-enumy-i-konfiguracja-pól)
11. [Przepływy end-to-end (scenariusze użycia)](#11-przepływy-end-to-end-scenariusze-użycia)
12. [Ograniczenia, założenia i uwagi końcowe](#12-ograniczenia-założenia-i-uwagi-końcowe)
- [Załącznik A: Pełny indeks plików źródłowych](#załącznik-a-pełny-indeks-plików-źródłowych)
- [Załącznik B: Endpointy API (skrót)](#załącznik-b-endpointy-api-skrót)

---

## 1. Wprowadzenie i przegląd projektu

Aplikacja „Faktury" to desktopowy program okienkowy (Java/Swing) służący do wystawiania
**faktur sprzedaży (FVS)** oraz zarządzania bazą **kontrahentów**. Działa lokalnie na
komputerze użytkownika, a dane przechowuje w plikach JSON w katalogu roboczym — nie wymaga
serwera ani bazy danych.

Najważniejsze funkcje systemu:

- **Faktury** — tworzenie, edycja i usuwanie faktur wraz z pozycjami (produktami/usługami),
  automatyczne wyliczanie wartości netto, VAT i brutto oraz automatyczne nadawanie numeru faktury.
- **Pozycje faktury** — edytowalna tabela pozycji z bieżącym przeliczaniem wartości po każdej zmianie.
- **Kontrahenci** — tworzenie, edycja i usuwanie kontrahentów wraz z adresem.
- **Integracja z API NIP (biała lista podatników VAT)** — pobieranie nazwy i adresu kontrahenta
  na podstawie numeru NIP.
- **Integracja z API NBP** — automatyczne pobieranie kursu waluty dla faktur w walucie innej niż PLN.

Punktem wejścia aplikacji jest klasa `Main` (`com.saas.faktury.Main`), która inicjuje motyw
graficzny i otwiera główne okno. Artefakt Maven to `com.saas:faktury` (wersja `1.0-SNAPSHOT`).
Lista funkcji dostępnych w aplikacji odzwierciedlona jest w menu bocznym (`MenuPanel`):
*Lista faktur*, *Dodaj fakturę*, *Lista Kontrahentów*, *Dodaj kontrahenta*.

### 1.1. Słownik pojęć

| Pojęcie | Znaczenie w aplikacji |
|---|---|
| **Faktura** | Dokument sprzedaży reprezentowany przez klasę `Invoice`; zawiera nagłówek (numer, daty, kontrahent, waluta, kurs, sumy) oraz listę pozycji. |
| **Pozycja faktury** | Pojedynczy wiersz faktury (`InvoiceItem`) — produkt lub usługa z ilością, ceną, stawką VAT, rabatem i marżą. |
| **Kontrahent** | Odbiorca faktury (`Contractor`) — firma lub osoba z danymi identyfikacyjnymi (kod, nazwa, NIP) i adresem. |
| **NIP** | Numer Identyfikacji Podatkowej (10 cyfr); klucz wyszukiwania w białej liście podatników VAT. |
| **Kurs waluty** | Współczynnik przeliczeniowy (`exchangeRate`) pobierany z API NBP dla walut innych niż PLN. |
| **Netto** | Wartość pozycji/faktury przed naliczeniem VAT. |
| **VAT** | Kwota podatku od towarów i usług naliczana od wartości netto wg stawki. |
| **Brutto** | Wartość netto powiększona o VAT. |
| **Marża** | Kwota doliczana do wartości pozycji (zwiększa netto). |
| **Rabat** | Kwota odejmowana od wartości pozycji (zmniejsza netto). |

---

## 2. Wymagania i uruchomienie projektu

Sekcja zawiera komplet informacji potrzebnych do zbudowania i uruchomienia aplikacji od zera.

### 2.1. Wymagania środowiska

| Element | Wartość |
|---|---|
| Wersja Javy | **Java 25** (`maven.compiler.source` i `maven.compiler.target` = `25`) |
| System budowania | **Apache Maven** |
| Kodowanie źródeł | **UTF-8** (`project.build.sourceEncoding`) |
| Typ aplikacji | Okienkowa (Swing/AWT) — wymaga środowiska graficznego (desktop) |

Aplikacja korzysta z bibliotek Swing/AWT, dlatego musi być uruchamiana w środowisku
z dostępem do interfejsu graficznego (nie działa w trybie czysto serwerowym/headless).

### 2.2. Zależności zewnętrzne (biblioteki)

Wszystkie zależności deklarowane są w `pom.xml`:

| Biblioteka | Wersja | Rola w aplikacji |
|---|---|---|
| **FlatLaf** (`com.formdev:flatlaf`) | 3.4.1 | Nowoczesny wygląd interfejsu (Look-and-Feel); konfiguracja w `AppTheme`. |
| **Jackson Databind** (`com.fasterxml.jackson.core:jackson-databind`) | 2.17.0 | Serializacja i deserializacja obiektów do/z JSON (trwałość, parsowanie odpowiedzi API). |
| **Jackson Datatype JSR-310** (`com.fasterxml.jackson.datatype:jackson-datatype-jsr310`) | 2.17.0 | Obsługa typów `java.time` (m.in. `LocalDate`) podczas serializacji JSON. |
| **JetBrains Annotations** (`org.jetbrains:annotations`) | RELEASE | Adnotacje wspomagające analizę kodu. |
| **LGoodDatePicker** (`com.github.lgooddatepicker:LGoodDatePicker`) | 11.2.1 | Komponent wyboru daty (ustawienia formatu w `FormHelper`). |
| **JDatePicker** (`org.jdatepicker:jdatepicker`) | 1.3.4 | Komponent wyboru daty użyty w `AppDatePicker`. |

Komunikacja HTTP z zewnętrznymi API realizowana jest wbudowanym w JDK
`java.net.http.HttpClient` — **nie wymaga dodatkowej zależności**.

### 2.3. Budowanie i uruchamianie

Budowa projektu odbywa się standardowymi komendami Maven:

```bash
# Kompilacja i zbudowanie artefaktu
mvn clean package

# Uruchomienie klasy głównej
java -cp target/classes com.saas.faktury.Main
```

Punktem wejścia jest metoda `Main.main()`:

```java
public static void main(String[] args) {
    AppTheme.setup();              // konfiguracja motywu FlatLaf i UIManager
    MainWindow mainWindow = new MainWindow();  // utworzenie i wyświetlenie okna głównego
}
```

Po starcie:

1. `AppTheme.setup()` ustawia parametry wyglądu (kolory, zaokrąglenia, czcionka Segoe UI)
   i aktywuje FlatLaf (`FlatLightLaf.setup()`).
2. Konstruktor `MainWindow` buduje interfejs i wywołuje `setVisible(true)`.
3. Okno startuje **wyśrodkowane** (`setLocationRelativeTo(null)`) o rozmiarze **1500×800**
   pikseli, z tytułem `DMS`. Operacja zamknięcia okna kończy działanie aplikacji
   (`EXIT_ON_CLOSE`).

### 2.4. Lokalizacja i format przechowywanych danych

Dane zapisywane są lokalnie w katalogu **`data/`** względem katalogu roboczego, z którego
uruchomiono aplikację:

| Plik | Zawartość |
|---|---|
| `data/invoices.json` | Lista wszystkich faktur. |
| `data/contractors.json` | Lista wszystkich kontrahentów. |

Charakterystyka przechowywania danych:

- Katalog `data/` tworzony jest **automatycznie** przy pierwszym zapisie
  (`file.getParentFile().mkdirs()`).
- Format to **sformatowany JSON** (`SerializationFeature.INDENT_OUTPUT`), czytelny dla człowieka.
- Daty zapisywane są jako **tekst w formacie ISO** (np. `2026-06-07`), a nie jako liczbowe
  znaczniki czasu (`WRITE_DATES_AS_TIMESTAMPS` jest wyłączone).
- Brak bazy danych — dane są przenośne (wystarczy skopiować katalog `data/`), ale „podążają"
  za katalogiem uruchomienia: uruchomienie aplikacji z innego katalogu roboczego oznacza
  inny zestaw danych.

Przykładowa struktura wpisu w `data/contractors.json`:

```json
[ {
  "id" : "7f3c...-uuid",
  "code" : "K001",
  "fullName" : "Przykład Sp. z o.o.",
  "nip" : "1234567890",
  "email" : "kontakt@przyklad.pl",
  "phoneNumber" : "123456789",
  "address" : {
    "country" : "Polska",
    "province" : "mazowieckie",
    "city" : "Warszawa",
    "street" : "Przykładowa",
    "buildingNumber" : "10",
    "apartmentNumber" : "5",
    "zipCode" : "00-001"
  }
} ]
```

---

## 3. Architektura systemu

Aplikacja realizuje **warstwowy wzorzec MVC** z wyraźnym podziałem odpowiedzialności na pakiety
w obrębie `com.saas.faktury`:

| Warstwa | Pakiet | Odpowiedzialność |
|---|---|---|
| **Model** | `model` | Klasy domenowe (dane): `Invoice`, `InvoiceItem`, `Contractor`, `Address`. |
| **Trwałość** | `repository` | Wczytywanie i zapis danych do plików JSON (singletony). |
| **Logika biznesowa** | `service` | Reguły obliczeniowe, walidacja, integracje z API. |
| **Kontrolery** | `controller` | Obsługa zdarzeń UI; łączą widok z logiką. |
| **Widok** | `view` | Komponenty Swing: okna, panele, formularze, tabele, komponenty współdzielone. |
| **Narzędzia** | `utils` | Helpery, filtry, enumy konfiguracyjne, interfejsy, motyw. |

**Kierunek zależności** przebiega od interfejsu w stronę danych:

```
view  →  controller  →  service  →  repository  →  model
```

- **Widok** (np. `InvoiceFormPanel`) tworzy kontroler i przekazuje mu referencje do swoich pól.
- **Kontroler** (np. `InvoiceController`) odczytuje dane z pól widoku, buduje obiekt modelu
  i woła odpowiedni **serwis**.
- **Serwis** (np. `InvoiceService`) waliduje i przelicza dane, a następnie zapisuje je przez
  **repozytorium**.
- **Repozytorium** (np. `InvoiceRepository`) synchronizuje listę obiektów **modelu** z plikiem JSON.

### 3.1. Struktura pakietów i mapa plików

| Ścieżka (pakiet `com.saas.faktury`) | Warstwa | Rola |
|---|---|---|
| `Main` | start | Punkt wejścia; inicjuje motyw i okno główne. |
| `model/Invoice` | model | Faktura: nagłówek + lista pozycji + kontrahent + sumy. |
| `model/InvoiceItem` | model | Pojedyncza pozycja faktury z wartościami wyliczanymi. |
| `model/Contractor` | model | Kontrahent z adresem; `toString()` „nazwa [kod]". |
| `model/Address` | model | Adres kontrahenta (kraj, miasto, ulica, kod itd.). |
| `repository/InvoiceRepository` | trwałość | Singleton; CRUD faktur + generowanie numeru. |
| `repository/ContractorRepository` | trwałość | Singleton; CRUD kontrahentów. |
| `service/InvoiceService` | logika | Kalkulacje pozycji/faktury, walidacja faktury. |
| `service/ContractorService` | logika | Walidacja kontrahenta, reguła usuwania. |
| `service/NipService` | logika | Integracja z białą listą podatników VAT (NIP). |
| `service/CurrencyService` | logika | Integracja z API kursów walut NBP. |
| `controller/MainController` | kontroler | Obsługa menu i nawigacji. |
| `controller/invoice/InvoiceController` | kontroler | Zapis/edycja/usuwanie faktury, kurs walut. |
| `controller/invoice/InvoiceItemController` | kontroler | Dodawanie/usuwanie pozycji, przeliczanie sum. |
| `controller/invoice/InvoiceTableController` | kontroler | Otwieranie edycji faktury z listy. |
| `controller/contractor/ContractorController` | kontroler | Zapis/edycja/usuwanie kontrahenta, pobranie z NIP. |
| `controller/contractor/ContractorTableController` | kontroler | Otwieranie edycji kontrahenta z listy. |
| `view/layout/MainWindow` | widok | Ramka główna (menu + treść). |
| `view/layout/MenuPanel` | widok | Boczne menu z pozycjami nawigacji. |
| `view/layout/ContentPanel` | widok | Panel treści z `CardLayout` (przełączanie list). |
| `view/invoice/InvoiceTablePanel` | widok | Lista faktur (tabela). |
| `view/invoice/InvoiceFormPanel` | widok | Formularz faktury (nagłówek + pozycje). |
| `view/invoice/InvoiceItemPanel` | widok | Edytowalna tabela pozycji faktury. |
| `view/contractor/ContractorTablePanel` | widok | Lista kontrahentów (tabela). |
| `view/contractor/ContractorFormPanel` | widok | Formularz kontrahenta z przyciskiem „Pobierz". |
| `view/component/AppDialog` | widok | Modalny dialog wstrzykujący się do paneli `DialogSource`. |
| `view/component/FormField` | widok | Para etykieta + pole formularza. |
| `view/component/ContractorComboBox` | widok | Lista rozwijana kontrahentów z filtrowaniem. |
| `view/component/AppDatePicker` | widok | Komponent wyboru daty (JDatePicker). |
| `view/component/OptionMenuItem` | widok | Pozycja menu (kod akcji + nazwa wyświetlana). |
| `view/component/DataLabelFormatter` | widok | Formatowanie daty `yyyy-MM-dd` (klasa `DateLabelFormatter`). |
| `utils/AppTheme` | utils | Konfiguracja FlatLaf i palety kolorów. |
| `utils/FormHelper` | utils | Układanie pól (GridBag), formatowanie etykiet i liczb. |
| `utils/TableHelper` | utils | Konfiguracja wyglądu tabel, bezpieczne pobieranie wartości. |
| `utils/NumericDocumentFilter` | utils | Filtr ograniczający wpis do cyfr i separatorów. |
| `utils/NumericCellEditor` | utils | Edytor liczbowy komórek tabeli pozycji. |
| `utils/AddressParser` | utils | Rozbiór adresu z odpowiedzi API NIP. |
| `utils/enums/InvoiceField` | utils | Definicje pól faktury (etykieta/wymagalność/komunikat). |
| `utils/enums/InvoiceItemField` | utils | Definicje pól/kolumn pozycji + indeksy. |
| `utils/enums/ContractorField` | utils | Definicje pól kontrahenta. |
| `utils/enums/AddressField` | utils | Definicje pól adresu. |
| `utils/enums/InvoiceTableColumn` | utils | Kolumny tabeli faktur + indeksy. |
| `utils/enums/ContractorTableColumn` | utils | Kolumny tabeli kontrahentów + indeksy. |
| `utils/enums/VatRate` | utils | Stawki VAT (etykieta ↔ wartość, w tym „zw."). |
| `utils/enums/Dictionaries` | utils | Słowniki: formy płatności, waluty, jednostki. |
| `utils/interfaces/FieldDefinition` | utils | Wspólny kontrakt pól (etykieta/wymagalność/komunikat). |
| `utils/interfaces/DialogSource` | utils | Kontrakt wstrzykiwania dialogu do panelu. |

### 3.2. Wzorce i konwencje projektowe

W projekcie powtarzają się następujące rozwiązania:

- **Singleton repozytoriów** — `InvoiceRepository.getInstance()` i
  `ContractorRepository.getInstance()` zapewniają jedną wspólną instancję trzymającą dane
  w pamięci, dzięki czemu różne ekrany operują na spójnym zbiorze danych.
- **Interfejs `DialogSource`** — panel-formularz implementujący ten interfejs otrzymuje
  referencję do swojego okna dialogowego (`initWithDialog(JDialog)`). Mechanizm pozwala
  oddzielić budowę panelu od tworzenia okna i podpiąć kontrolery dopiero po utworzeniu dialogu.
- **Enumy implementujące `FieldDefinition`** — pola formularzy (`InvoiceField`,
  `InvoiceItemField`, `ContractorField`, `AddressField`) są jednym źródłem prawdy o etykiecie,
  wymagalności i komunikacie błędu. Te same enumy wykorzystywane są w widoku (etykiety) i
  w serwisach (walidacja).
- **`SwingWorker` do operacji sieciowych** — wywołania API (NIP, NBP) wykonywane są poza
  wątkiem zdarzeń (EDT), aby nie blokować interfejsu. Wynik lub błąd obsługiwany jest
  w metodzie `done()`.

---

## 4. Model danych (warstwa domenowa)

Pakiet `model` zawiera cztery klasy POJO (zwykłe obiekty z polami i akcesorami). Relacje
między nimi:

- `Invoice` zawiera **listę** obiektów `InvoiceItem` oraz **referencję** do jednego `Contractor`.
- `Contractor` zawiera jeden obiekt `Address`.

Każda z głównych encji (`Invoice`, `InvoiceItem`, `Contractor`) posiada **identyfikator
generowany jako UUID** w momencie utworzenia obiektu (`UUID.randomUUID().toString()`).
Identyfikator może zostać nadpisany metodą `setId()` (wykorzystywane przy edycji, aby
zachować ten sam identyfikator).

### 4.1. Faktura i pozycje faktury

**`Invoice`** — pola nagłówka faktury:

| Pole | Typ | Opis | Źródło |
|---|---|---|---|
| `id` | `String` (UUID) | Identyfikator faktury. | generowane |
| `invoiceNumber` | `String` | Numer faktury (np. `FVS/1/6/2026`). | generowane / wpisywane |
| `contractor` | `Contractor` | Kontrahent faktury. | wybierane |
| `issueDate` | `LocalDate` | Data wystawienia. | wprowadzane |
| `saleDate` | `LocalDate` | Data sprzedaży (podstawa kursu waluty). | wprowadzane |
| `dueDate` | `LocalDate` | Termin płatności. | wprowadzane |
| `payDate` | `LocalDate` | Data zapłaty (opcjonalna). | wprowadzane |
| `paymentType` | `String` | Forma płatności (Przelew/Gotówka/Karta). | wybierane |
| `currency` | `String` | Waluta (PLN/EUR/USD). | wybierane |
| `exchangeRate` | `BigDecimal` | Kurs waluty. | pobierane z API / wpisywane |
| `description` | `String` | Opis / uwagi. | wprowadzane |
| `orderNumber` | `String` | Numer zamówienia (opcjonalny). | wprowadzane |
| `orderDate` | `LocalDate` | Data zamówienia (opcjonalna). | wprowadzane |
| `projectName` | `String` | Nazwa projektu (opcjonalna). | wprowadzane |
| `items` | `List<InvoiceItem>` | Pozycje faktury. | wprowadzane |
| `netTotal` | `BigDecimal` | Suma netto. | **wyliczane** |
| `vatTotal` | `BigDecimal` | Suma VAT. | **wyliczane** |
| `grossTotal` | `BigDecimal` | Suma brutto. | **wyliczane** |

**`InvoiceItem`** — pola pojedynczej pozycji:

| Pole | Typ | Opis | Źródło |
|---|---|---|---|
| `id` | `String` (UUID) | Identyfikator pozycji. | generowane |
| `name` | `String` | Nazwa produktu. | wprowadzane |
| `code` | `String` | Kod produktu (opcjonalny). | wprowadzane |
| `unitType` | `String` | Jednostka (szt./kg./m./godz.). | wybierane |
| `quantity` | `BigDecimal` | Ilość. | wprowadzane |
| `unitPrice` | `BigDecimal` | Cena jednostkowa. | wprowadzane |
| `vatRate` | `BigDecimal` | Stawka VAT jako ułamek (np. 0.23). | wybierane |
| `discount` | `BigDecimal` | Rabat (kwota). | wprowadzane |
| `margin` | `BigDecimal` | Marża (kwota). | wprowadzane |
| `net` | `BigDecimal` | Wartość netto. | **wyliczane** |
| `vatAmount` | `BigDecimal` | Kwota VAT. | **wyliczane** |
| `gross` | `BigDecimal` | Wartość brutto. | **wyliczane** |

Wartości pieniężne reprezentowane są typem `BigDecimal`, co zapewnia dokładne obliczenia
bez błędów zaokrągleń typowych dla liczb zmiennoprzecinkowych.

### 4.2. Kontrahent i adres

**`Contractor`** — pola kontrahenta:

| Pole | Typ | Opis |
|---|---|---|
| `id` | `String` (UUID) | Identyfikator kontrahenta. |
| `code` | `String` | Kod (skrót) kontrahenta. |
| `fullName` | `String` | Pełna nazwa. |
| `nip` | `String` | Numer NIP. |
| `email` | `String` | Adres e-mail (opcjonalny). |
| `phoneNumber` | `String` | Telefon (opcjonalny). |
| `address` | `Address` | Adres kontrahenta. |

Metoda `Contractor.toString()` zwraca `fullName + " [" + code + "]"` — ten format jest
prezentowany na listach rozwijanych wyboru kontrahenta (`ContractorComboBox`).

**`Address`** — pola adresu: `country`, `province`, `city`, `street`, `buildingNumber`,
`apartmentNumber`, `zipCode` (wszystkie typu `String`).

---

## 5. Warstwa trwałości (repozytoria)

Oba repozytoria (`InvoiceRepository`, `ContractorRepository`) działają na tej samej zasadzie:

- są **singletonami** (jedna instancja przez całe działanie aplikacji),
- trzymają listę obiektów **w pamięci** (`List<Invoice>` / `List<Contractor>`),
- po **każdej** zmianie danych (add/update/delete) wywołują `saveToFile()`, czyli zapisują
  całą listę do pliku JSON,
- przy pierwszym utworzeniu instancji wczytują dane z pliku (`loadFromFile()` w konstruktorze).

Konfiguracja `ObjectMapper` (Jackson) jest wspólna dla obu repozytoriów:

```java
new ObjectMapper()
    .registerModule(new JavaTimeModule())                 // obsługa LocalDate
    .enable(SerializationFeature.INDENT_OUTPUT)            // czytelny, wcięty JSON
    .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS); // daty jako tekst ISO
```

**Wczytywanie (`loadFromFile`)** jest odporne na brak danych przy starcie:

- jeśli plik nie istnieje — metoda kończy się bez błędu (lista pozostaje pusta),
- jeśli plik istnieje, ale jest pusty (`length() == 0`) — również kończy bez błędu,
- w przeciwnym razie odczytuje listę przez `TypeReference<List<...>>`; błąd odczytu
  jest opakowywany w `RuntimeException`.

**Zapis (`saveToFile`)**:

- jeśli plik nie istnieje, tworzy strukturę katalogów (`getParentFile().mkdirs()`),
- jeśli mimo to katalog nie powstał — rzuca `RuntimeException` z bezwzględną ścieżką,
- zapisuje całą listę do pliku i wypisuje na konsolę komunikat `Zapisano dane do pliku`.

### 5.1. Operacje CRUD i wyszukiwanie po ID

| Metoda | Działanie |
|---|---|
| `getAll()` | Zwraca **kopię** listy (`new ArrayList<>(...)`), aby zewnętrzny kod nie modyfikował stanu repozytorium. |
| `getElementById(id)` | Wyszukiwanie **liniowe** po UUID; zwraca obiekt lub `null`, jeśli nie znaleziono. |
| `add(obj)` | Dodaje obiekt do listy, zapisuje plik, zwraca dodany obiekt. |
| `update(obj)` | Wyszukuje obiekt o tym samym `id`, podmienia go (`set(i, obj)`), zapisuje plik; zwraca obiekt lub `null`. |
| `delete(id)` | Usuwa obiekt o danym `id`, zapisuje plik; zwraca `true`/`false`. |

### 5.2. Generowanie numeru faktury

Metoda `InvoiceRepository.getNextInvoiceNumber()` tworzy numer wg schematu:

```
FVS/{kolejny}/{miesiąc}/{rok}
```

Algorytm:

1. Pobiera bieżącą datę (miesiąc, rok).
2. Jeśli lista faktur **nie jest pusta**, odczytuje numer **ostatniej** faktury na liście
   i rozbija go po znaku `/` na części.
3. Jeśli miesiąc i rok ostatniej faktury są **takie same** jak bieżące — zwraca numer
   z kolejnym numerem porządkowym (`lastSeq + 1`).
4. W przeciwnym razie (zmiana miesiąca/roku lub brak faktur) — zwraca `FVS/1/{miesiąc}/{rok}`,
   czyli **resetuje numerację**.

**Przypadek brzegowy:** metoda zakłada, że numer ostatniej faktury ma format `FVS/seq/month/year`
(rozbicie na 4 części przez `split("/")` i parsowanie liczb na pozycjach 1–3). Numer
w innym formacie spowodowałby błąd parsowania.

---

## 6. Warstwa logiki biznesowej (services)

Pakiet `service` zawiera cztery serwisy. Dwa z nich odpowiadają za logikę czysto obliczeniową
i walidacyjną (`InvoiceService`, `ContractorService`), a dwa za integracje z zewnętrznymi API
(`NipService`, `CurrencyService` — opisane w sekcji 7).

### 6.1. Kalkulacje faktury (InvoiceService)

`InvoiceService` korzysta z `InvoiceRepository` i udostępnia metody obliczeniowe oraz operacje
na fakturach i pozycjach.

**Wyliczenie pozycji** (`calculateInvoiceItemHeader`):

```
net      = ilość * cena_jednostkowa + marża - rabat
vat      = net * stawka_VAT
brutto   = net * (1 + stawka_VAT)
```

**Wyliczenie nagłówka faktury** (`calculateInvoiceHeader`) sumuje wartości wszystkich pozycji:

```
netTotal   = Σ net
vatTotal   = Σ vat
grossTotal = Σ brutto
```

Operacje na pozycjach automatycznie przeliczają sumy faktury:

| Metoda | Działanie |
|---|---|
| `addInvoiceItem(item, invoice)` | Wylicza wartości pozycji, dodaje ją do faktury, przelicza sumy. |
| `updateInvoiceItem(id, item, invoice)` | Podmienia pozycję o danym `id`, przelicza sumy. |
| `removeInvoiceItem(id, invoice)` | Usuwa pozycję o danym `id`, przelicza sumy. |

Operacje zapisu faktury (`addInvoice`, `updateInvoice`) najpierw wołają `validate(...)`,
a następnie delegują zapis do repozytorium. `deleteInvoice(id)` usuwa fakturę bez walidacji.

### 6.2. Walidacja danych

Walidacja oparta jest na enumach pól implementujących `FieldDefinition`. Dla każdego pola
sprawdzane jest, czy jest wymagane (`isRequired()`), a w razie braku wartości dodawany jest
komunikat błędu z enuma (`getErrorMessage()`). Wszystkie błędy są **agregowane** i — jeśli
lista nie jest pusta — zgłaszane jako **jeden** `RuntimeException` z komunikatami połączonymi
znakami nowej linii.

**Walidacja faktury** (`InvoiceService.validate`):

- `null` faktura → `RuntimeException("Błąd walidacji: Brak faktury")`,
- wymagane: kontrahent, numer faktury, data wystawienia, data sprzedaży, termin płatności,
  forma płatności, waluta,
- kurs waluty musi być **większy od zera** (`exchangeRate > 0`),
- faktura musi zawierać **co najmniej jedną pozycję**,
- dla każdej pozycji sprawdzane są: nazwa, jednostka, cena jednostkowa (> 0), ilość (> 0);
  komunikaty poprzedzane są numerem pozycji (`Pozycja {n}: ...`).

**Walidacja kontrahenta** (`ContractorService.validate`):

- `null` kontrahent → `RuntimeException("Błąd walidacji: Brak kontrahenta")`,
- wymagane: kod, nazwa, NIP,
- brak adresu → komunikat `Brak adresu`; w przeciwnym razie wymagane: kraj, miasto, ulica,
  numer budynku, kod pocztowy.

### 6.3. Reguły biznesowe usuwania kontrahenta

`ContractorService.deleteContractor(id)` realizuje **walidację międzyobiektową**: przed
usunięciem kontrahenta przeszukuje wszystkie faktury i jeśli którakolwiek ma przypisanego
kontrahenta o danym `id`, **blokuje** operację, zgłaszając:

```
Nie można usunąć kontrahenta — jest przypisany do faktury {numer_faktury}
```

Dzięki temu zachowana zostaje integralność danych — nie można usunąć kontrahenta, do którego
odwołuje się istniejąca faktura.

### 6.4. Przegląd integracji zewnętrznych

Aplikacja korzysta z **dwóch integracji HTTP**:

- **`NipService`** — pobiera dane kontrahenta z białej listy podatników VAT (Ministerstwo Finansów).
- **`CurrencyService`** — pobiera kurs waluty z API Narodowego Banku Polskiego (NBP).

Szczegóły obu integracji, w tym pełną obsługę błędów i przypadków brzegowych, opisuje sekcja 7.

---

## 7. Integracje z API zewnętrznymi i obsługa błędów

Obie integracje realizowane są wbudowanym `java.net.http.HttpClient`, metodą GET, a odpowiedzi
parsowane są biblioteką Jackson (`JsonNode`). Wywołania uruchamiane są z poziomu UI poprzez
`SwingWorker`, aby nie blokować wątku zdarzeń.

### 7.1. Integracja: biała lista podatników VAT (NIP)

Serwis `NipService` odpytuje API Ministerstwa Finansów:

```
GET https://wl-api.mf.gov.pl/api/search/nip/{nip}?date={dzisiejsza_data}
```

Z odpowiedzi odczytywane są pola ze ścieżki `result.subject`:

- `name` → pełna nazwa kontrahenta,
- `workingAddress` → adres działalności (przekazywany do `AddressParser`).

Wynik mapowany jest do rekordu:

```java
public record NipData(String fullName, AddressData address) {}
public record AddressData(String street, String buildingNumber, String zipCode, String city) {}
```

**Przepływ użycia:** w formularzu kontrahenta (`ContractorFormPanel`) użytkownik wpisuje NIP
i klika przycisk **„Pobierz"**. `ContractorController` waliduje wejście i uruchamia
`SwingWorker`, który w tle wywołuje `NipService.fetchByNip(nip)`. Po zakończeniu pola
formularza (nazwa, ulica, numer budynku, kod pocztowy, miasto) są automatycznie uzupełniane.

#### 7.1.1. Walidacja wejścia i przypadki brzegowe NIP

**Walidacja przed wywołaniem API** (w `ContractorController`):

1. Z pola NIP usuwane są wszystkie znaki niebędące cyframi (`replaceAll("[^0-9]", "")`).
2. Jeśli po oczyszczeniu NIP jest pusty → ostrzeżenie `Podaj NIP przed pobraniem danych.`
   (`JOptionPane.WARNING_MESSAGE`), wywołanie API nie następuje.
3. Jeśli NIP nie ma **dokładnie 10 cyfr** → ostrzeżenie `NIP musi składać się z 10 cyfr.`,
   wywołanie API nie następuje.

**Blokada przycisku w trakcie pobierania:** przed startem `SwingWorker` przycisk jest
wyłączany i otrzymuje etykietę `Pobieranie...`; w metodzie `done()` przywracana jest etykieta
`Pobierz` i przycisk jest ponownie włączany.

**Obsługa odpowiedzi API** (w `NipService.fetchByNip`):

| Sytuacja | Reakcja |
|---|---|
| HTTP 404 | `RuntimeException("Nie znaleziono kontrahenta dla NIP: " + nip)` |
| Błąd `IOException` / `InterruptedException` | `RuntimeException("Nie udało się pobrać danych dla NIP: " + nip)` |

Wyjątek zgłoszony w tle jest przenoszony przez `get()` w `done()` i prezentowany użytkownikowi
w oknie `JOptionPane` (`ERROR_MESSAGE`) z treścią `ex.getCause().getMessage()`.

#### 7.1.2. Parsowanie adresu z odpowiedzi (AddressParser)

`AddressParser.parse(raw)` rozbija tekstowy adres (`workingAddress`) na elementy składowe
za pomocą wyrażeń regularnych. Logika:

1. Jeśli wejście jest `null` lub puste → zwraca `AddressData(null, null, null, null)`.
2. Adres jest dzielony po **pierwszym** przecinku na dwie części: część „ulica + numer"
   oraz część „kod + miasto". Jeśli nie da się podzielić na dwie części → zwraca puste pola.
3. Z części „kod + miasto" wyrażenie `(\d{2}-\d{3})\s+(.*)` wyodrębnia **kod pocztowy**
   (format `00-000`) i **miasto**.
4. W części „ulica + numer" ostatnia spacja oddziela **ulicę** od **numeru budynku**.
   Jeśli spacji nie ma — całość traktowana jest jako ulica, a numer budynku pozostaje `null`.

**Przypadki brzegowe:** dla nietypowego formatu (brak przecinka, brak kodu pocztowego, brak
spacji) parser **nie zgłasza wyjątku** — zwraca pola, których nie udało się rozpoznać, jako
`null`. Pola te po prostu nie zostaną uzupełnione w formularzu (kontroler ustawia tylko te,
które są różne od `null`).

### 7.2. Integracja: kursy walut NBP (CurrencyService)

Serwis `CurrencyService` odpytuje API NBP (tabela A):

```
GET http://api.nbp.pl/api/exchangerates/rates/a/{waluta}/{data}/?format=json
```

Z odpowiedzi odczytywany jest kurs średni — ścieżka `rates[0].mid`.

**Przepływ użycia:** w formularzu faktury (`InvoiceFormPanel`) zmiana **waluty** lub **daty
sprzedaży** wyzwala (przez `InvoiceController`) `SwingWorker`, który w tle pobiera kurs i
automatycznie ustawia pole **„Kurs waluty"**.

#### 7.2.1. Logika doboru daty kursu i przypadki brzegowe

Metoda `getExchangeRate(currency, saleDate)` działa wg reguł:

1. **PLN** → zwraca natychmiast `BigDecimal.ONE` (kurs 1), **bez** wywołania API. W formularzu
   pole kursu ustawiane jest wówczas na `1,0000`.
2. Kurs brany jest z **dnia poprzedzającego** datę sprzedaży (`saleDate.minusDays(1)`); jeśli
   data sprzedaży jest `null`, przyjmowany jest dzień poprzedzający dzisiejszą datę.
3. Wykonywana jest pętla do **7 prób**: jeśli odpowiedź ma kod **404** (dzień wolny / brak
   tabeli kursów), data cofana jest o kolejny dzień (`minusDays(1)`) i próba jest powtarzana.
4. Po uzyskaniu poprawnej odpowiedzi zwracany jest kurs `rates[0].mid`.
5. Po wyczerpaniu 7 prób → `RuntimeException("Brak kursu NBP dla {waluta} w okolicy daty {data}")`.

**Obsługa błędów:**

| Sytuacja | Reakcja |
|---|---|
| Kod 404 (do 7 razy) | Cofnięcie daty o 1 dzień i ponowienie próby. |
| Brak kursu po 7 próbach | `RuntimeException("Brak kursu NBP dla ...")` |
| Błąd `IOException` / `InterruptedException` | `RuntimeException("Nie udało się pobrać kursu waluty: " + currency)` |

W `InvoiceController` wyjątek z tła jest przechwytywany w `done()` i wyświetlany w oknie
`JOptionPane` (`ERROR_MESSAGE`) z treścią z `getCause().getMessage()`.

### 7.3. Wzorzec obsługi błędów w UI (podsumowanie)

W aplikacji obowiązuje spójny wzorzec rozróżniający dwa rodzaje błędów:

- **Błędy walidacji (synchroniczne)** — zgłaszane przez serwisy jako `RuntimeException`
  podczas zapisu; kontroler przechwytuje je bezpośrednio (`try/catch`) i pokazuje w oknie
  `JOptionPane` z tytułem `Błąd walidacji`.
- **Błędy integracji (asynchroniczne)** — operacje sieciowe biegną w `SwingWorker` poza
  wątkiem EDT. Wyjątek przenoszony jest przez `get()` jako `ExecutionException`, a do
  użytkownika trafia komunikat oryginalnej przyczyny (`getCause().getMessage()`) w oknie
  `JOptionPane`.

Dzięki temu interfejs nie zawiesza się podczas oczekiwania na odpowiedź API, a użytkownik
otrzymuje czytelny komunikat zarówno przy błędach danych, jak i przy błędach sieci.

---

## 8. Interfejs użytkownika (warstwa view)

Główne okno aplikacji dzieli się na dwie części:

- **Menu** (lewa strona, `MenuPanel`) — lista funkcji.
- **Panel treści** (środek, `ContentPanel`) — przełączany `CardLayout`-em obszar wyświetlający
  listę faktur lub listę kontrahentów.

Formularze (dodawania/edycji faktury i kontrahenta) otwierane są jako **modalne okna
dialogowe** (`AppDialog`).

### 8.1. Układ główny i nawigacja

**`MainWindow`** (rozszerza `JFrame`) buduje ramę z układem `BorderLayout`:

- `MenuPanel` umieszczony w `JScrollPane` po stronie `WEST`,
- `ContentPanel` w `CENTER`.

Po zbudowaniu UI tworzony jest `MainController`, który podpina nasłuch wyboru w menu.

**`MenuPanel`** wyświetla tytuł „MENU" oraz `JList` z pozycjami typu `OptionMenuItem`.
Każda pozycja ma **kod akcji** (`codeId`) i **nazwę wyświetlaną** (`displayName`):

| Kod (`codeId`) | Nazwa wyświetlana | Akcja |
|---|---|---|
| `InvoiceList` | Lista faktur | Pokazuje listę faktur. |
| `AddInvoice` | Dodaj fakturę | Otwiera formularz nowej faktury. |
| `ContractorList` | Lista Kontrahentów | Pokazuje listę kontrahentów. |
| `AddContractor` | Dodaj kontrahenta | Otwiera formularz nowego kontrahenta. |

Konwencja kodów: kod kończący się na `List` → pokaż odpowiednią listę; kod zaczynający się
od `Add` → otwórz dialog dodawania.

**`ContentPanel`** używa `CardLayout` i przechowuje dwie karty: `InvoiceTablePanel`
(pod kluczem `InvoiceList`) oraz `ContractorTablePanel` (pod kluczem `ContractorList`).
Metoda `showPanel(name)` najpierw odświeża odpowiednią tabelę (`refresh()`), a następnie
przełącza widoczną kartę.

### 8.2. Ekran faktur (lista i formularz)

**Lista faktur (`InvoiceTablePanel`)** — tabela tylko do odczytu z kolumnami:

| Kolumna | Zawartość |
|---|---|
| `id` | Identyfikator (ukryty — szerokość 0). |
| `l.p.` | Liczba porządkowa. |
| Numer faktury | Numer FVS. |
| Kontrahent | Pełna nazwa kontrahenta. |
| Netto / Vat / Brutto | Sumy faktury. |
| Waluta | Kod waluty. |
| Data sprzedaży / Termin płatności / Data wystawienia | Daty. |

Kolumna `id` jest ukryta (min/max/width = 0), ale przechowuje UUID potrzebny do otwarcia
edycji. **Podwójne kliknięcie** wiersza otwiera formularz edycji wybranej faktury
(`InvoiceTableController`).

**Formularz faktury (`InvoiceFormPanel`)** implementuje `DialogSource`. Pola rozłożone są
w dwóch kolumnach (lewa/prawa) przy użyciu `GridBagLayout`:

- **Lewa kolumna:** numer faktury (tylko do odczytu), kontrahent (z przyciskiem `+` dodania
  nowego kontrahenta), forma płatności, waluta, kurs waluty, oraz pola sum Netto/Vat/Brutto
  (tylko do odczytu).
- **Prawa kolumna:** data wystawienia, data sprzedaży, termin płatności, data zapłaty, data
  zamówienia, numer zamówienia, nazwa projektu, opis.

Pod nagłówkiem osadzony jest **`InvoiceItemPanel`** (tabela pozycji), a na dole przyciski:
**Zapisz**, **Anuluj** oraz **Usuń fakturę** (widoczny tylko w trybie edycji).

Tryby pracy formularza:

- **Dodawanie** (`invoice == null`): numer faktury pobierany jest z
  `InvoiceRepository.getNextInvoiceNumber()`, daty domyślne to dzień bieżący (termin płatności
  = +2 tygodnie), kurs domyślny `1,0000`, sumy `0,00`, przycisk usuwania ukryty.
- **Edycja** (`invoice != null`): pola wypełniane są wartościami istniejącej faktury, przycisk
  usuwania widoczny.

Pola tylko do odczytu (numer faktury, sumy) mają wyłączoną edycję i wyróżniony wygląd
(`setNonEditableField`). Na pola liczbowe (kurs, sumy) nałożony jest `NumericDocumentFilter`.

**Tabela pozycji (`InvoiceItemPanel`)** to edytowalny `JTable` z kolumnami: l.p., Nazwa
produktu, Kod produktu, Jednostka, Ilość, Cena jedn., Stawka Vat, Rabat, Marża, Netto, Vat,
Brutto. Cechy:

- kolumna **l.p.** jest wyliczana automatycznie (numer wiersza) i nieedytowalna,
- kolumny **Netto/Vat/Brutto** są nieedytowalne (wyliczane),
- **Jednostka** i **Stawka Vat** mają edytory rozwijane (`JComboBox`),
- kolumny liczbowe (Ilość, Cena, Rabat, Marża) używają `NumericCellEditor`,
- przyciski `+` (dodaj wiersz), `-` (usuń zaznaczony), **Usuń wszystkie**,
- po każdej zmianie wartości wiersz jest przeliczany, a sumy faktury aktualizowane na bieżąco.

### 8.3. Ekran kontrahentów (lista i formularz)

**Lista kontrahentów (`ContractorTablePanel`)** — tabela tylko do odczytu z kolumnami:
`id` (ukryta), l.p., Kod, Nazwa, NIP, Email, Telefon, Kraj, Miasto. **Podwójne kliknięcie**
wiersza otwiera formularz edycji (`ContractorTableController`).

**Formularz kontrahenta (`ContractorFormPanel`)** implementuje `DialogSource`. Pola w dwóch
kolumnach:

- **Lewa kolumna:** Kod, Nazwa, NIP (z przyciskiem **„Pobierz"** — integracja z API NIP),
  Email, Telefon.
- **Prawa kolumna (adres):** Kraj, Województwo, Miasto, Ulica, Nr budynku, Nr lokalu, Kod pocztowy.

Na dole przyciski: **Zapisz**, **Anuluj** oraz **Usuń kontrahenta** (widoczny tylko w trybie
edycji). Po zamknięciu dialogu lista kontrahentów jest **odświeżana** (`refresh()`), dzięki
nasłuchowi zdarzenia zamknięcia okna podpiętemu w kontrolerze nadrzędnym.

### 8.4. Komponenty wielokrotnego użytku

| Komponent | Rola |
|---|---|
| **`FormField<T>`** | Para etykieta (`JLabel`) + pole (`JComponent`). Ustawia domyślny rozmiar (200×25), wpisuje wartość początkową, udostępnia `getText()/setText()` dla pól tekstowych oraz `getDocument()`. |
| **`AppDialog`** | Modalny `JDialog` (1300×600, wyśrodkowany). Jeśli przekazany panel implementuje `DialogSource`, wywołuje na nim `initWithDialog(this)` — wstrzykuje siebie do panelu, co pozwala podpiąć kontrolery. |
| **`ContractorComboBox`** | Edytowalna lista rozwijana kontrahentów z **filtrowaniem** po nazwie/kodzie w miarę wpisywania tekstu. Udostępnia `getSelectedContractor()` oraz `refreshContractors()` (przeładowanie listy z repozytorium). |
| **`AppDatePicker`** | Komponent wyboru daty (JDatePicker) z polskimi etykietami („Dziś", „Miesiąc", „Rok") i formatem `yyyy-MM-dd`. Udostępnia `getDate()/setDate(LocalDate)`. |
| **`OptionMenuItem`** | Pozycja menu: kod akcji + nazwa wyświetlana; `toString()` zwraca nazwę. Waliduje, że oba pola nie są puste. |
| **`DataLabelFormatter`** | Plik zawiera klasę `DateLabelFormatter` formatującą daty w `yyyy-MM-dd`. |

**Rola interfejsu `DialogSource`:** panel formularza (`InvoiceFormPanel`,
`ContractorFormPanel`) nie tworzy własnego okna. Okno (`AppDialog`) po utworzeniu wywołuje
`initWithDialog`, przekazując panelowi referencję do siebie. Dopiero wtedy panel tworzy
kontroler (`addButtonTrigger`) i podpina listenery przycisków — które potrzebują referencji
do dialogu, aby móc go zamknąć (`dispose()`) po zapisie.

### 8.5. Motyw i wygląd (AppTheme)

Klasa `AppTheme` definiuje paletę kolorów oraz konfiguruje `UIManager` i FlatLaf. Metoda
`setup()` wywoływana jest w `Main` przed utworzeniem okna.

Paleta kolorów:

| Stała | Wartość RGB | Zastosowanie |
|---|---|---|
| `COLOR_SURFACE` | (220, 235, 255) | Tło zaznaczeń w tabelach. |
| `COLOR_DARK` | (45, 45, 45) | Tło menu, kolor tekstu zaznaczeń tabel. |
| `COLOR_BORDER` | (210, 210, 210) | Linie siatki tabel. |
| `COLOR_ACCENT` | (100, 180, 255) | Kolor akcentu (zaznaczenia, fokus). |
| `COLOR_BACKGROUND` | (250, 250, 250) | Tło paneli. |
| `COLOR_TEXT_DISABLED` | DARK_GRAY | Tekst pól wyłączonych. |
| `COLOR_FIELD_DISABLED` | (240, 240, 240) | Tło pól wyłączonych. |

Wybrane ustawienia `UIManager`: zaokrąglenia przycisków/komponentów (`arc = 8`), czcionka
domyślna **Segoe UI 13**, wysokość wierszy tabel **35 px**, wysokość nagłówka tabeli 30 px,
kolor akcentu komponentów. Na końcu metoda aktywuje jasny motyw `FlatLightLaf.setup()`.

---

## 9. Warstwa kontrolerów (obsługa zdarzeń)

Kontrolery łączą widok z logiką: rejestrują listenery przycisków i tabel, odczytują dane
z pól formularza, budują obiekty modelu, wywołują serwisy i prezentują wynik lub błąd w UI.

| Kontroler | Obsługiwany ekran/akcja |
|---|---|
| `MainController` | Menu i nawigacja. |
| `InvoiceController` | Zapis/edycja/usuwanie faktury, kurs waluty. |
| `InvoiceItemController` | Pozycje faktury (dodawanie/usuwanie, przeliczanie sum). |
| `InvoiceTableController` | Otwieranie edycji faktury z listy. |
| `ContractorController` | Zapis/edycja/usuwanie kontrahenta, pobranie danych z NIP. |
| `ContractorTableController` | Otwieranie edycji kontrahenta z listy. |

### 9.1. Sterowanie menu i nawigacją

`MainController.addMenuListListener()` podpina `ListSelectionListener` do menu. Po wybraniu
pozycji odczytuje jej kod (`getCodeId()`) i:

- kod kończący się na `List` → `contentPanel.showPanel(kod)` (pokazanie listy),
- `AddInvoice` → utworzenie `InvoiceFormPanel(null)` i otwarcie `AppDialog`,
- `AddContractor` → utworzenie `ContractorFormPanel(null)` i otwarcie `AppDialog`; po zamknięciu
  dialogu odświeżana jest lista kontrahentów.

Po każdej akcji zaznaczenie w menu jest czyszczone (`clearSelection()`), aby ten sam element
można było wybrać ponownie.

### 9.2. Kontrolery faktury i pozycji

**`InvoiceController`** — w listenerze przycisku **Zapisz**:

1. Odczytuje wszystkie wiersze tabeli pozycji, parsując wartości liczbowe (zamiana przecinka
   na kropkę). Stawka VAT odczytywana jest z usunięciem `%` i zamianą `zw.` na `0`. Błędy
   formatu liczb gromadzone są na liście (`Pozycja {n}: nieprawidłowy format liczby`).
2. Odczytuje kurs waluty (również z obsługą błędu formatu).
3. Jeśli wystąpiły błędy formatu → pokazuje je w oknie `JOptionPane` (`Błąd formatu danych`)
   i przerywa.
4. Odczytuje pozostałe pola nagłówka (numer, kontrahent, daty, forma płatności, waluta, opis,
   dane zamówienia, sumy).
5. Buduje obiekt `Invoice` i — w zależności od trybu — wywołuje `updateInvoice` (edycja,
   z zachowaniem `id`) albo `addInvoice` (nowa faktura). Po sukcesie zamyka dialog.
6. Błąd walidacji (`RuntimeException` z serwisu) pokazywany jest w oknie `JOptionPane`
   (`Błąd walidacji`).

Pozostałe przyciski: **Anuluj** zamyka dialog; **Usuń fakturę** usuwa fakturę i zamyka dialog;
**`+`** (dodaj kontrahenta) otwiera formularz nowego kontrahenta, a po jego zamknięciu odświeża
listę kontrahentów w polu wyboru i zaznacza ostatnio dodanego.

Integracja kursu waluty: zmiana waluty lub daty sprzedaży uruchamia `Runnable`
`updateExchangeRate`, który dla PLN ustawia `1,0000`, a dla innych walut pobiera kurs przez
`CurrencyService` w `SwingWorker` i wpisuje go do pola kursu.

**`InvoiceItemController`** obsługuje przyciski tabeli pozycji:

- **`+`** dodaje nowy wiersz z wartościami domyślnymi (jednostka `szt.`, stawka `23%`, kwoty
  `0,00`) i przechodzi do edycji nazwy,
- **Usuń wszystkie** czyści tabelę,
- **`-`** usuwa zaznaczony wiersz (po zatrzymaniu ewentualnej edycji komórki).

Dodatkowo nasłuchuje zmian modelu tabeli (`TableModelListener`): po edycji kolumny istotnej
dla obliczeń przelicza wartości wiersza (`updateInvoiceItemTotal`) i sumy faktury
(`updateInvoiceTotals`), z zaokrągleniem `HALF_UP` do 2 miejsc.

**`InvoiceTableController`** po podwójnym kliknięciu odczytuje `id` z ukrytej kolumny,
pobiera fakturę z repozytorium, otwiera formularz edycji w `AppDialog` i po zamknięciu okna
odświeża listę faktur.

### 9.3. Kontrolery kontrahenta

**`ContractorController`** — w listenerze przycisku **Zapisz** odczytuje pola formularza
(dane kontrahenta i adresu), buduje obiekty `Address` i `Contractor`, a następnie wywołuje
`updateContractor` (edycja) lub `addContractor` (nowy). Błędy walidacji prezentowane są
w `JOptionPane` (`Błąd walidacji`). **Anuluj** zamyka dialog; **Usuń kontrahenta** wywołuje
`deleteContractor` — przy próbie usunięcia kontrahenta przypisanego do faktury pojawia się
komunikat blokujący (sekcja 6.3).

Przycisk **„Pobierz"** uruchamia integrację NIP (sekcja 7.1): walidacja NIP, blokada przycisku,
`SwingWorker` z wywołaniem `NipService`, uzupełnienie pól po sukcesie, komunikat błędu po
niepowodzeniu.

**`ContractorTableController`** po podwójnym kliknięciu odczytuje `id`, pobiera kontrahenta
z repozytorium, otwiera formularz edycji i po zamknięciu okna odświeża listę.

---

## 10. Narzędzia pomocnicze, enumy i konfiguracja pól

Pakiet `utils` zawiera helpery, filtry/edytory liczbowe oraz enumy stanowiące centralną
konfigurację pól i kolumn (etykiety, wymagalność, komunikaty błędów, indeksy kolumn).

### 10.1. Helpery formularzy i tabel

**`FormHelper`**:

- `addField(...)` — umieszcza parę etykieta + pole w `GridBagLayout`; wariant z przyciskiem
  dokłada przycisk po prawej stronie pola (używane przy NIP „Pobierz" i kontrahencie „+").
- `addFields(...)` — dodaje wiele pól kolejno w wierszach.
- `formatLabel(field)` — buduje etykietę: nazwa + opcjonalna `*` dla pól wymaganych + `:`.
- `formatDecimal(value)` — formatuje `BigDecimal` zamieniając kropkę na przecinek; `null`
  → `0,00`.
- `datePickerDateFormat()` — ustawienia formatu daty `yyyy-MM-dd` dla LGoodDatePicker.

**`TableHelper`**:

- `configureTableLayout(...)` — ustawia wygląd tabeli (zaznaczenia, wysokość wiersza 35,
  linie siatki, kolory); dla tabel nieedytowalnych wyłącza edytor i fokus.
- `getStringValue(...)` — bezpieczne pobranie wartości tekstowej komórki (`null` → `""`).
- `getBigDecimalValue(...)` — bezpieczne pobranie wartości liczbowej (`null`/puste →
  `BigDecimal.ZERO`; zamiana przecinka na kropkę).

### 10.2. Kontrola wprowadzania liczb

- **`NumericDocumentFilter`** — `DocumentFilter` dopuszczający w polach tekstowych jedynie
  cyfry oraz separatory `.` i `,` (wzorzec `[0-9.,]*`). Stosowany na polu kursu i polach sum.
- **`NumericCellEditor`** — edytor komórek tabeli pozycji oparty na `JTextField` z nałożonym
  `NumericDocumentFilter`; edycja rozpoczyna się po pojedynczym kliknięciu.

Oba elementy chronią obliczenia przed nieprawidłowym formatem danych wprowadzanych przez użytkownika.

### 10.3. Enumy pól, kolumn i słowniki

**Enumy pól** (implementują `FieldDefinition`: `getLabel()`, `isRequired()`, `getErrorMessage()`):

- `InvoiceField` — pola faktury; wymagane m.in.: numer, kontrahent, daty (wystawienia,
  sprzedaży, termin), forma płatności, waluta, kurs, pozycje. Opcjonalne: data zapłaty,
  numer/data zamówienia, nazwa projektu, opis.
- `InvoiceItemField` — pola/kolumny pozycji wraz z **indeksem** kolumny (0–11); wymagane:
  nazwa, jednostka, ilość, cena jednostkowa, stawka VAT.
- `ContractorField` — wymagane: kod, nazwa, NIP; opcjonalne: email, telefon.
- `AddressField` — wymagane: kraj, miasto, ulica, nr budynku, kod pocztowy; opcjonalne:
  województwo, nr lokalu.

**Enumy kolumn tabel** (etykieta + indeks):

- `InvoiceTableColumn` — kolumny listy faktur (0: `id` ukryta, 1: l.p., ...).
- `ContractorTableColumn` — kolumny listy kontrahentów (implementuje `FieldDefinition`
  z `isRequired()=false`).

**`VatRate`** — stawki VAT jako para etykieta ↔ wartość:

| Etykieta | Wartość |
|---|---|
| `23%` | 0.23 |
| `8%` | 0.08 |
| `5%` | 0.05 |
| `0%` | 0 |
| `zw.` | 0 |

Metoda `fromLabel(label)` zamienia etykietę na wartość (`zw.` i `0%` dają 0); nieznana
etykieta → `RuntimeException("Nieznana stawka VAT: ...")`. `getLabels()` zwraca tablicę
etykiet do listy rozwijanej.

**`Dictionaries`** — słowniki wartości stałych:

| Słownik | Wartości |
|---|---|
| `PAYMENT_TYPES` | Przelew, Gotówka, Karta |
| `CURRENCIES` | PLN, EUR, USD |
| `UNIT_TYPES` | szt., kg., m., godz. |

**`FieldDefinition`** to wspólny kontrakt (interfejs) zapewniający, że każde pole udostępnia
etykietę, informację o wymagalności i komunikat błędu — wykorzystywany zarówno w widoku
(`FormHelper.formatLabel`), jak i w walidacji w serwisach.

---

## 11. Przepływy end-to-end (scenariusze użycia)

Poniższe scenariusze pokazują współdziałanie wszystkich warstw „od kliknięcia do zapisu na dysku".

### 11.1. Dodanie kontrahenta z pobraniem danych po NIP

1. Użytkownik wybiera w menu **Dodaj kontrahenta** → `MainController` tworzy
   `ContractorFormPanel(null)` i otwiera `AppDialog`.
2. `AppDialog` wywołuje `initWithDialog`, panel tworzy `ContractorController` i podpina listenery.
3. Użytkownik wpisuje **NIP** i klika **„Pobierz"**.
4. `ContractorController` waliduje NIP (oczyszcza ze znaków, sprawdza długość 10 cyfr),
   blokuje przycisk i uruchamia `SwingWorker`.
5. `SwingWorker` w tle wywołuje `NipService.fetchByNip(nip)` → zapytanie GET do API MF →
   parsowanie odpowiedzi → `AddressParser` rozbija adres.
6. W `done()` pola formularza (nazwa, ulica, nr budynku, kod, miasto) zostają uzupełnione;
   przycisk wraca do stanu `Pobierz`. Błąd → komunikat w `JOptionPane`.
7. Użytkownik uzupełnia brakujące pola (np. kod, kraj) i klika **Zapisz**.
8. `ContractorController` buduje `Contractor` + `Address` i wywołuje
   `ContractorService.addContractor`.
9. Serwis **waliduje** dane; przy braku błędów `ContractorRepository.add` dopisuje obiekt do
   listy i **zapisuje** `data/contractors.json`.
10. Dialog zostaje zamknięty, a lista kontrahentów **odświeżona**.

### 11.2. Wystawienie faktury z pozycjami i kursem waluty

1. Użytkownik wybiera w menu **Dodaj fakturę** → `MainController` tworzy
   `InvoiceFormPanel(null)` i otwiera `AppDialog`.
2. Numer faktury jest automatycznie pobierany z `InvoiceRepository.getNextInvoiceNumber()`;
   daty i kurs przyjmują wartości domyślne.
3. Użytkownik wybiera **kontrahenta** z listy (`ContractorComboBox` z filtrowaniem).
4. Użytkownik dodaje **pozycje** przyciskiem `+` w `InvoiceItemPanel` i wypełnia wartości.
   Po każdej zmianie `InvoiceItemController` przelicza wartości wiersza (netto/VAT/brutto)
   oraz sumy faktury (z zaokrągleniem `HALF_UP`).
5. Użytkownik wybiera **walutę** lub zmienia **datę sprzedaży** → `InvoiceController`
   uruchamia `SwingWorker`, który przez `CurrencyService` pobiera kurs z API NBP (dla PLN
   kurs = 1) i ustawia pole **„Kurs waluty"**.
6. Użytkownik klika **Zapisz** → `InvoiceController` parsuje wszystkie pozycje i pola nagłówka,
   sprawdza format liczb, buduje obiekt `Invoice`.
7. `InvoiceService.addInvoice` **waliduje** fakturę (kontrahent, numer, daty, waluta, kurs > 0,
   min. 1 pozycja, poprawność pozycji).
8. Przy braku błędów `InvoiceRepository.add` dopisuje fakturę i **zapisuje** `data/invoices.json`.
9. Dialog zostaje zamknięty, a lista faktur **odświeżona**.

---

## 12. Ograniczenia, założenia i uwagi końcowe

Z analizy kodu wynikają następujące świadome ograniczenia i założenia:

- **Brak bazy danych** — trwałość opiera się na plikach JSON. Nie ma mechanizmu kontroli
  współbieżnego dostępu; równoległe uruchomienie wielu instancji mogłoby prowadzić do nadpisań.
- **Zależność danych od katalogu uruchomienia** — pliki tworzone są względem katalogu
  roboczego (`data/`). Uruchomienie z innego katalogu oznacza inny zestaw danych.
- **Zapis całości po każdej zmianie** — każda operacja add/update/delete przepisuje cały plik
  JSON; dane trzymane są w całości w pamięci.
- **Założenie formatu numeru faktury** — generator numeru zakłada schemat `FVS/seq/month/year`
  i parsuje numer ostatniej faktury; ręczna zmiana formatu numeru mogłaby zaburzyć numerację.
- **Heurystyka parsowania adresu z API NIP** — `AddressParser` zakłada określony układ pola
  `workingAddress` (przecinek, kod `00-000`, spacja przed numerem budynku). Nietypowy format
  skutkuje niewypełnieniem części pól (bez zgłaszania błędu).
- **Pola pomocnicze pozycji** — w tabeli pozycji pola Netto/Vat/Brutto są wyliczane i tylko
  do odczytu; wartości wprowadza się przez ilość, cenę, stawkę, rabat i marżę.
- **Stałe słowniki** — listy form płatności, walut i jednostek są zaszyte w `Dictionaries`;
  rozszerzenie wymaga zmiany w kodzie.

Powyższe punkty stanowią naturalne kierunki ewentualnego rozwoju (np. baza danych,
konfigurowalne słowniki, bardziej odporne parsowanie adresu), nie wpływając na poprawność
bieżącego działania aplikacji w zakładanym scenariuszu użycia.

---

## Załącznik A: Pełny indeks plików źródłowych

| Plik (`com.saas.faktury`) | Warstwa | Odpowiedzialność | Sekcja |
|---|---|---|---|
| `Main` | start | Punkt wejścia; motyw + okno główne. | 2.3 |
| `model/Invoice` | model | Faktura (nagłówek + pozycje + kontrahent + sumy). | 4.1 |
| `model/InvoiceItem` | model | Pozycja faktury z wartościami wyliczanymi. | 4.1 |
| `model/Contractor` | model | Kontrahent z adresem. | 4.2 |
| `model/Address` | model | Adres kontrahenta. | 4.2 |
| `repository/InvoiceRepository` | trwałość | CRUD faktur + numer faktury. | 5 |
| `repository/ContractorRepository` | trwałość | CRUD kontrahentów. | 5 |
| `service/InvoiceService` | logika | Kalkulacje i walidacja faktury. | 6.1, 6.2 |
| `service/ContractorService` | logika | Walidacja i reguła usuwania kontrahenta. | 6.2, 6.3 |
| `service/NipService` | logika | Integracja z białą listą VAT (NIP). | 7.1 |
| `service/CurrencyService` | logika | Integracja z kursami NBP. | 7.2 |
| `controller/MainController` | kontroler | Menu i nawigacja. | 9.1 |
| `controller/invoice/InvoiceController` | kontroler | Zapis/edycja/usuwanie faktury, kurs. | 9.2 |
| `controller/invoice/InvoiceItemController` | kontroler | Pozycje + przeliczanie sum. | 9.2 |
| `controller/invoice/InvoiceTableController` | kontroler | Edycja faktury z listy. | 9.2 |
| `controller/contractor/ContractorController` | kontroler | Zapis/edycja/usuwanie + NIP. | 9.3 |
| `controller/contractor/ContractorTableController` | kontroler | Edycja kontrahenta z listy. | 9.3 |
| `view/layout/MainWindow` | widok | Ramka główna. | 8.1 |
| `view/layout/MenuPanel` | widok | Boczne menu. | 8.1 |
| `view/layout/ContentPanel` | widok | Panel treści (`CardLayout`). | 8.1 |
| `view/invoice/InvoiceTablePanel` | widok | Lista faktur. | 8.2 |
| `view/invoice/InvoiceFormPanel` | widok | Formularz faktury. | 8.2 |
| `view/invoice/InvoiceItemPanel` | widok | Tabela pozycji faktury. | 8.2 |
| `view/contractor/ContractorTablePanel` | widok | Lista kontrahentów. | 8.3 |
| `view/contractor/ContractorFormPanel` | widok | Formularz kontrahenta. | 8.3 |
| `view/component/AppDialog` | widok | Modalny dialog (`DialogSource`). | 8.4 |
| `view/component/FormField` | widok | Etykieta + pole. | 8.4 |
| `view/component/ContractorComboBox` | widok | Lista kontrahentów z filtrowaniem. | 8.4 |
| `view/component/AppDatePicker` | widok | Wybór daty. | 8.4 |
| `view/component/OptionMenuItem` | widok | Pozycja menu. | 8.4 |
| `view/component/DataLabelFormatter` | widok | Formatter daty `yyyy-MM-dd`. | 8.4 |
| `utils/AppTheme` | utils | Motyw FlatLaf i paleta. | 8.5 |
| `utils/FormHelper` | utils | Układanie pól, formatowanie. | 10.1 |
| `utils/TableHelper` | utils | Wygląd tabel, pobieranie wartości. | 10.1 |
| `utils/NumericDocumentFilter` | utils | Filtr liczbowy pól. | 10.2 |
| `utils/NumericCellEditor` | utils | Edytor liczbowy komórek. | 10.2 |
| `utils/AddressParser` | utils | Rozbiór adresu z API NIP. | 7.1.2 |
| `utils/enums/InvoiceField` | utils | Pola faktury. | 10.3 |
| `utils/enums/InvoiceItemField` | utils | Pola/kolumny pozycji. | 10.3 |
| `utils/enums/ContractorField` | utils | Pola kontrahenta. | 10.3 |
| `utils/enums/AddressField` | utils | Pola adresu. | 10.3 |
| `utils/enums/InvoiceTableColumn` | utils | Kolumny tabeli faktur. | 10.3 |
| `utils/enums/ContractorTableColumn` | utils | Kolumny tabeli kontrahentów. | 10.3 |
| `utils/enums/VatRate` | utils | Stawki VAT. | 10.3 |
| `utils/enums/Dictionaries` | utils | Słowniki stałych. | 10.3 |
| `utils/interfaces/FieldDefinition` | utils | Kontrakt pól. | 3.2, 10.3 |
| `utils/interfaces/DialogSource` | utils | Kontrakt wstrzykiwania dialogu. | 3.2, 8.4 |

## Załącznik B: Endpointy API (skrót)

| Integracja | URL | Metoda | Odczytywane pola | Sytuacje błędów i reakcja |
|---|---|---|---|---|
| **Biała lista VAT (NIP)** | `https://wl-api.mf.gov.pl/api/search/nip/{nip}?date={dziś}` | GET | `result.subject.name`, `result.subject.workingAddress` | **404** → „Nie znaleziono kontrahenta dla NIP: ..."; **IO/przerwanie** → „Nie udało się pobrać danych dla NIP: ...". Walidacja wejścia: tylko cyfry, dokładnie 10 znaków. |
| **Kursy walut (NBP)** | `http://api.nbp.pl/api/exchangerates/rates/a/{waluta}/{data}/?format=json` | GET | `rates[0].mid` | **PLN** → kurs 1 bez wywołania; **404** → cofnięcie daty o dzień (do 7 prób); brak kursu po próbach → „Brak kursu NBP dla ..."; **IO/przerwanie** → „Nie udało się pobrać kursu waluty: ...". |
