# Zapis eksperymentów

Jak przeprowadzany jest eksperyment

1. Wybór 18 publicznych repozytoriów 50-100 commitów z gotowym projektem. 6 z nich będzie w 100% skończone i na nich zostanie sprawdzona skuteczność wykrywania gotowych zadań. 9 z nich będzie w 100% skończone, ale do planu zostanie dodane kilka zadań, które nie były w ramach repozytorium realizowane. W tych 9 repozytoriach sprawdzona zostanie skuteczność wykrywania niezrealizowanych zadań. 3 ostatnie repozytoria będą w trakcie aktualizowania. Będzie określone na jakim etapie produkcji są i jakie zmiany zamierza się wporwadzić. Ma to pokazać skuteczność aplikacji w wykrywania zadań w trakcie robienia. 
2. Wygenerowanie planu na podstawie aktualnego opisu projektu w [README.md](http://readme.md/) repozytorium
3. Sklonowanie repozytorium na własne konto GitHub i poproszenie systemu o zaktualizowanie zadań (zakładam, że sklonowane repozytorium jest skończonym projektem wiec kazde zadanie z wygenerowanego planu powinno być ustawione jako "done")
Instrukcje o sprawdzeniu postępów prac były identyczne w każdym omawianym repozytorium. Rozmowa o generowaniu planu w każdym przypadku była inna, bo plany musiały być różne dla każdego repozytorium.
Skuteczność przedstawiono jako (statusy zmienione na done/każde zadanie) x 100%
W ramach eksperymentu dopuszczono maksymalnie 4 wiadomości od użytkownika na temat aktualizowania statusów zadań.

Repozytorium:

---

1. [https://github.com/Lian-Cunanan/FloodMonitor_Offline](https://github.com/Lian-Cunanan/FloodMonitor_Offline) (ostatni commit bbd893aac1634063e3673c5c0918a71ea70017a8)

Prompt interview:
Chcę zrealizować projekt: system IoT do monitorowania zagrożenia powodziowego i sterowania bramą przeciwpowodziową przy użyciu ESP32.

Technologie: ESP32, Arduino/C++, HTML, CSS, JavaScript, WebSocket, HC-SR04, DHT22, YL-83, LDR, serwomechanizm, SQLite.

Wymagania projektu: Odczyty czujników wody, temperatury, wilgotności, deszczu i światła; analiza poziomu zagrożenia; automatyczne i ręczne sterowanie bramą; tryby AUTO, MAINTENANCE i SLEEP; lokalny panel WWW, aktualizacje pomiarów, obsługa użytkowników, rejestrowanie zdarzeń i reset ustawień.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

Prompt do wygenerowania planu:

Przygotuj szczegółowy plan realizacji projektu **IoT Flood Monitor Pro — system monitorowania zagrożenia powodziowego z wykorzystaniem ESP32**.

Celem projektu jest stworzenie systemu IoT, który monitoruje warunki środowiskowe, wykrywa zagrożenie powodziowe, umożliwia sterowanie bramą przeciwpowodziową oraz udostępnia interfejs WWW do zarządzania urządzeniem.

Technologie: ESP32, Arduino/C++, HTML, CSS, JavaScript, WebSocket, czujniki HC-SR04 i DHT22, czujnik deszczu YL-83, fotorezystor LDR, serwomechanizm, SQLite.

Projekt podziel na następujące etapy i zadania:

### Etap 1. Konfiguracja i obsługa urządzenia ESP32

1. Przygotowanie projektu ESP32 wraz z konfiguracją środowiska Arduino/PlatformIO.
2. Implementacja konfiguracji pinów i inicjalizacji podłączonych urządzeń.
3. Utworzenie punktu dostępowego Wi-Fi ESP32 oraz lokalnego serwera WWW.
4. Implementacja captive portal z przekierowaniem DNS.

### Etap 2. Obsługa czujników i monitorowanie zagrożenia

1. Implementacja pomiaru poziomu wody za pomocą czujnika ultradźwiękowego HC-SR04.
2. Implementacja odczytu temperatury i wilgotności z czujnika DHT22.
3. Implementacja odczytu czujnika deszczu i natężenia światła.
4. Implementacja analizy poziomu wody i sygnalizacji zagrożenia na podstawie progów alarmowych.

### Etap 3. Sterowanie mechanizmem przeciwpowodziowym

1. Implementacja sterowania serwomechanizmem bramy przeciwpowodziowej.
2. Implementacja automatycznego otwierania i zamykania bramy zależnie od poziomu wody.
3. Implementacja ręcznego sterowania bramą z możliwością nadpisania działania automatycznego.
4. Implementacja trybów działania AUTO, MAINTENANCE i SLEEP, w tym oszczędzania energii i wybudzania urządzenia.

### Etap 4. Interfejs WWW i zarządzanie użytkownikami

1. Przygotowanie responsywnego panelu WWW prezentującego aktualne dane z czujników.
2. Implementacja aktualizacji odczytów w czasie rzeczywistym z wykorzystaniem JavaScript i WebSocket.
3. Implementacja panelu sterowania bramą i konfiguracji parametrów systemu.
4. Implementacja formularzy rejestracji i logowania użytkowników.
5. Implementacja przechowywania kont użytkowników, zarządzania sesjami oraz kontroli dostępu.

### Etap 5. Rejestrowanie danych i administracja systemem

1. Implementacja rejestrowania pomiarów czujników wraz ze znacznikami czasu.
2. Implementacja rejestrowania aktywności użytkowników i zdarzeń systemowych.
3. Implementacja funkcji przywracania ustawień fabrycznych urządzenia.

Każde zadanie powinno dotyczyć konkretnej funkcjonalności oprogramowania, której realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza wskazany zakres projektu. Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ po utworzeniu planu ich wykonanie zostanie niezależnie ocenione przez agenta śledzącego postęp prac.

---

1. [https://github.com/harismuneer/Typing-Tutor](https://github.com/harismuneer/Typing-Tutor) (ostatni commit df2427fbf9f01ab679c93a238e0d669ab2fe1cc4)

Prompt do interview:
Chcę zrealizować projekt: edukacyjną grę C++ rozwijającą szybkość i poprawność pisania na klawiaturze.

Technologie: C++, grafika konsolowa, GDI32, G++, Code::Blocks.

Wymagania projektu: Interfejs gry z polem wpisywania tekstu, pięcioma nieruchomymi polami słów i jednym ruchomym; wprowadzanie słów bez cofania znaków; ruch i kolizje pól; porównywanie słów; punktacja, pięć żyć, zwycięstwo po 10 punktach, porażka po utracie żyć oraz cztery poziomy trudności.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

Prompt do wygenerowania planu:
Chcę stworzyć grę edukacyjną **Typing Tutor** w języku C++, której celem będzie ćwiczenie szybkości i poprawności pisania na klawiaturze.

Gra powinna posiadać graficzny interfejs wykorzystujący konsolę oraz umożliwiać użytkownikowi rozgrywkę polegającą na wpisywaniu wyświetlanych słów i dopasowywaniu ich do odpowiednich pól.

Technologie: C++, grafika konsolowa, biblioteka GDI32, kompilator G++ lub środowisko Code::Blocks.

Podziel realizację projektu na następujące etapy:

### Etap 1. Przygotowanie projektu i interfejsu gry

1. Przygotowanie struktury projektu C++ z możliwością kompilacji i uruchomienia.
2. Implementacja graficznego interfejsu gry w środowisku konsolowym.
3. Utworzenie pola tekstowego (Typing Box), w którym gracz będzie wpisywać słowa.
4. Wyświetlanie pięciu nieruchomych pól zawierających słowa oraz jednego ruchomego pola ze słowem.

### Etap 2. Mechanika wpisywania i poruszania słów

1. Implementacja obsługi wpisywania znaków z klawiatury do pola tekstowego.
2. Zablokowanie możliwości usuwania wpisanych znaków za pomocą klawiszy Backspace i Delete.
3. Implementacja sprawdzania zgodności wpisanego słowa ze słowem znajdującym się w ruchomym polu.
4. Implementacja pionowego poruszania się pola zawierającego słowo.
5. Implementacja przesuwania ruchomego pola w lewo po poprawnym wpisaniu słowa.
6. Implementacja wykrywania kolizji ruchomego pola z jednym z pięciu nieruchomych pól.
7. Implementacja porównywania słów w polach po wykryciu kolizji.

### Etap 3. Punktacja i system żyć

1. Implementacja naliczania jednego punktu za poprawne dopasowanie słów po kolizji.
2. Implementacja systemu pięciu początkowych żyć gracza.
3. Implementacja utraty jednego życia za błędnie wpisane słowo.
4. Implementacja utraty jednego życia za niepoprawne dopasowanie słów po kolizji.
5. Implementacja zakończenia gry zwycięstwem po zdobyciu 10 punktów.
6. Implementacja zakończenia gry porażką po utracie wszystkich pięciu żyć.

### Etap 4. Poziomy trudności

1. Implementacja czterech poziomów trudności gry.
2. Implementacja możliwości wyboru poziomu trudności przez użytkownika.
3. Implementacja stopniowego zwiększania trudności rozgrywki na kolejnych poziomach.

Plan powinien zawierać konkretne zadania programistyczne, których realizację można zweryfikować poprzez analizę kodu źródłowego repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza przedstawione wymagania. Wszystkie zadania ustaw początkowo na status `not_started`, ponieważ ich faktyczna realizacja zostanie później oceniona przez agenta monitorującego postęp prac.

---

1. [https://github.com/ClaudioKamoda/Restaurant-App](https://github.com/ClaudioKamoda/Restaurant-App) - bac068393deb5d5b745da1b74b40facee5b1348d

Prompt do interview:
Chcę zrealizować projekt: responsywną aplikację internetową do przeglądania oferty restauracji i przygotowywania zamówień.

Technologie: Vue.js, Vue Router, Vuex, JavaScript, Sass/SCSS, Axios, JSON Server, SVG.

Wymagania projektu: Nawigacja i kategorie produktów, lokalne API, pobieranie i filtrowanie danych, prezentacja produktów, koszyk z edycją ilości i obliczaniem sumy, usuwanie pozycji po potwierdzeniu, uwagi do zamówienia, formularz danych klienta, adres dostawy, rodzaj płatności, walidacja oraz interfejs mobilny.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

Prompt do wygenerowania planu:

Chcę stworzyć responsywną aplikację internetową **Restaurant App**, umożliwiającą użytkownikom przeglądanie oferty restauracji, wybieranie produktów, zarządzanie koszykiem oraz przechodzenie przez formularz zamówienia.

Aplikacja powinna działać na komputerach i urządzeniach mobilnych, posiadać intuicyjną nawigację oraz korzystać z przykładowych danych produktów udostępnianych przez lokalne API.

**Technologie:** Vue.js, Vue Router, Vuex, JavaScript, Sass/SCSS, Axios, JSON Server, SVG, Feather Icons.

Podziel projekt na następujące etapy i zadania:

### Etap 1. Konfiguracja i podstawowy interfejs

1. Przygotowanie projektu Vue.js oraz konfiguracja środowiska uruchomieniowego.
2. Integracja Sass/SCSS i przygotowanie globalnych stylów aplikacji.
3. Dodanie fontów oraz ikon produktów w formacie SVG wraz z ich obsługą.
4. Implementacja i stylowanie bocznego panelu nawigacyjnego.
5. Dostosowanie panelu nawigacyjnego do urządzeń mobilnych.
6. Implementacja routingu aplikacji za pomocą Vue Router.

### Etap 2. Oferta restauracji i pobieranie danych

1. Konfiguracja JSON Server jako lokalnego API udostępniającego dane produktów.
2. Integracja Axios w celu pobierania danych z API.
3. Implementacja widoku produktów restauracji wraz ze stylowaniem.
4. Dostosowanie widoku produktów do ekranów urządzeń mobilnych.
5. Integracja Vuex do zarządzania stanem aplikacji.
6. Implementacja filtrowania wyświetlanych produktów na podstawie wybranej kategorii w nawigacji.
7. Dodanie zdjęć produktów oraz danych przykładowych do `db.json`.
8. Implementacja animacji ładowania podczas pobierania i prezentowania produktów.

### Etap 3. Koszyk zakupowy

1. Implementacja widoku koszyka wraz ze stylowaniem.
2. Implementacja zmiany ilości produktów w koszyku, bez możliwości ustawienia wartości ujemnej.
3. Implementacja obliczania i wyświetlania łącznej wartości koszyka.
4. Implementacja informacji o pustym koszyku.
5. Implementacja dostępu do koszyka na urządzeniach mobilnych wraz z odpowiednią nawigacją.
6. Implementacja komponentu dodawania produktu do koszyka z możliwością określenia jego ilości.
7. Implementacja okna modalnego służącego do potwierdzania usunięcia produktu z koszyka.
8. Implementacja dodawania uwag do produktów lub zamówienia w wersji mobilnej i desktopowej.

### Etap 4. Formularz zamówienia

1. Implementacja widoku zamówienia (Payment View).
2. Implementacja sekcji danych klienta w formularzu zamówienia.
3. Implementacja sekcji adresu dostawy.
4. Implementacja okna modalnego do dodawania nowego adresu wraz z walidacją danych.
5. Implementacja wyświetlania zapisanego adresu w postaci karty.
6. Implementacja sekcji wyboru lub prezentacji rodzaju płatności.
7. Implementacja końcowej walidacji formularza zamówienia.

### Etap 5. Responsywność i dopracowanie aplikacji

1. Dostosowanie widoku zamówienia do urządzeń mobilnych.
2. Dopracowanie responsywności wszystkich głównych widoków aplikacji.
3. Poprawienie obsługi identyfikatorów produktów w koszyku w celu uniknięcia duplikatów.

Każde zadanie powinno być możliwe do zweryfikowania poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności nieuwzględnionych w wymaganiach, takich jak prawdziwa integracja z bramką płatniczą, system logowania użytkowników, backend produkcyjny czy panel administracyjny.

Nadaj wszystkim zadaniom początkowy status `not_started`, ponieważ ich realizacja zostanie następnie oceniona przez agenta monitorującego postęp prac na podstawie repozytorium GitHub

---

1. [https://github.com/medyas/WallBay](https://github.com/medyas/WallBay) - 26f5f6796bc7ab300e17d4dbf55f533897b71d42

prompt do interview:
Chcę zrealizować projekt: aplikację na Androida do wyszukiwania, pobierania, edytowania i ustawiania zdjęć jako tapety.

Technologie: Android, integracje API Pixabay, Pexels i Unsplash, biblioteka PhotoEditor.

Wymagania projektu: Przeglądanie i wyszukiwanie zdjęć z trzech serwisów, prezentacja szczegółów zdjęć, dodawanie do ulubionych, pobieranie zdjęć w tle, zaznaczanie wielu elementów, zbiorcze pobieranie i dodawanie do ulubionych, edycja zdjęć, udostępnianie obrazów i odnośników oraz ustawianie tapety telefonu.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Scrum, realizacja sprintami po 2 tyg i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

prompt:
Chcę stworzyć aplikację mobilną na Androida o nazwie **WallBay**, umożliwiającą użytkownikom wyszukiwanie, przeglądanie, pobieranie, edytowanie i udostępnianie zdjęć oraz ustawianie ich jako tapety urządzenia.

Aplikacja będzie korzystać z trzech zewnętrznych serwisów udostępniających obrazy: Pixabay, Pexels i Unsplash.

Projekt podziel na następujące etapy i zadania:

### Etap 1. Przygotowanie aplikacji i integracja źródeł danych

1. Utworzenie projektu aplikacji mobilnej na platformę Android.
2. Przygotowanie interfejsu użytkownika umożliwiającego nawigację między funkcjonalnościami aplikacji.
3. Implementacja integracji z API Pixabay w celu pobierania zdjęć.
4. Implementacja integracji z API Pexels w celu pobierania zdjęć.
5. Implementacja integracji z API Unsplash w celu pobierania zdjęć.

### Etap 2. Przeglądanie i wyszukiwanie zdjęć

1. Implementacja przeglądania zdjęć dostępnych w zintegrowanych serwisach.
2. Implementacja wyszukiwania zdjęć na podstawie fraz wpisywanych przez użytkownika.
3. Implementacja prezentowania szczegółowych informacji i statystyk dotyczących wybranego zdjęcia.

### Etap 3. Zarządzanie ulubionymi i pobieranie zdjęć

1. Implementacja dodawania wybranych zdjęć do ulubionych.
2. Implementacja przeglądania zapisanych ulubionych zdjęć.
3. Implementacja pobierania oryginalnych plików zdjęć na urządzenie.
4. Implementacja pobierania zdjęć z wykorzystaniem usługi działającej w tle.
5. Implementacja możliwości zaznaczania wielu zdjęć jednocześnie.
6. Implementacja zbiorczego dodawania zaznaczonych zdjęć do ulubionych.
7. Implementacja zbiorczego pobierania zaznaczonych zdjęć.

### Etap 4. Edycja zdjęć

1. Implementacja możliwości otwierania wybranego zdjęcia w edytorze wewnątrz aplikacji.
2. Integracja biblioteki PhotoEditor w celu umożliwienia edycji zdjęć.
3. Implementacja obsługi edytowanego zdjęcia w ramach aplikacji.

### Etap 5. Udostępnianie zdjęć i ustawianie tapety

1. Implementacja udostępniania zdjęć do innych aplikacji, w tym serwisów społecznościowych.
2. Implementacja udostępniania odnośnika do wybranego zdjęcia.
3. Implementacja ustawiania wybranego zdjęcia jako tapety urządzenia bezpośrednio z aplikacji.

Plan powinien zawierać zadania dotyczące konkretnych funkcjonalności, których realizację można zweryfikować na podstawie kodu źródłowego repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza przedstawione wymagania, takich jak konta użytkowników, płatności, komentowanie zdjęć czy publikowanie własnych fotografii na serwerze.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich realizacja zostanie następnie oceniona przez agenta monitorującego postęp prac.

---

1. [https://github.com/brandonegg/song-recommendations](https://github.com/brandonegg/song-recommendations) - 4bfaede48e49f5c05e1ef276a00c492723980997

prompt do interview:
Chcę zrealizować projekt: internetowy system wyszukiwania piosenek i rekomendowania podobnych utworów na podstawie ich cech muzycznych.

Technologie: Next.js, Node.js, Python, Redis, Neo4j, Docker, Docker Compose.

Wymagania projektu: Obsługa zbioru Spotify 1.2 Million Songs, import danych CSV, indeksowanie tekstowe w Redis, reprezentacja utworów i relacji podobieństwa w Neo4j, obliczanie podobieństwa cosinusowego, wyznaczanie 15 najbliższych utworów, wyszukiwanie piosenek i prezentacja rekomendacji w interfejsie WWW.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Scrum, realizacja sprintami po 2 tyg. i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

prompt do plannera:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Konfiguracja projektu i infrastruktury

1. Utworzenie projektu aplikacji internetowej Next.js.
2. Przygotowanie konfiguracji środowiskowej aplikacji z wykorzystaniem pliku `.env`.
3. Przygotowanie pliku Dockerfile umożliwiającego uruchamianie aplikacji Next.js w kontenerze.
4. Przygotowanie konfiguracji Docker Compose uruchamiającej aplikację Next.js oraz bazy danych Redis i Neo4j.
5. Konfiguracja trwałego przechowywania danych Redis i Neo4j z wykorzystaniem wolumenów Dockera.

### Etap 2. Przygotowanie danych muzycznych

1. Przygotowanie obsługi zbioru danych Spotify 1.2 Million Songs w formacie CSV.
2. Implementacja skryptu Python umożliwiającego odczyt danych utworów muzycznych z pliku CSV.
3. Implementacja mechanizmu importowania danych potrzebnych do wyszukiwania tekstowego do Redis.
4. Implementacja mechanizmu tworzenia węzłów reprezentujących utwory muzyczne w bazie grafowej Neo4j.
5. Przygotowanie procesu inicjalizacji baz danych przy użyciu skryptów projektu.

### Etap 3. Obliczanie podobieństwa i budowanie rekomendacji

1. Implementacja obliczania podobieństwa cosinusowego między utworami na podstawie ich cech muzycznych.
2. Implementacja mechanizmu identyfikowania 15 najbardziej podobnych utworów dla danego utworu.
3. Implementacja zapisywania relacji podobieństwa między utworami w Neo4j.
4. Przygotowanie mechanizmu pobierania rekomendowanych utworów na podstawie relacji zapisanych w bazie grafowej.

### Etap 4. Wyszukiwanie muzyki i interfejs użytkownika

1. Implementacja interfejsu WWW umożliwiającego korzystanie z systemu rekomendacji.
2. Implementacja wyszukiwania tekstowego utworów z wykorzystaniem danych przechowywanych w Redis.
3. Implementacja obsługi wyboru utworu, dla którego mają zostać wyświetlone rekomendacje.
4. Implementacja prezentowania rekomendowanych utworów na podstawie danych pobieranych z Neo4j.
5. Integracja aplikacji Next.js z bazami Redis i Neo4j w celu realizacji wyszukiwania i rekomendacji.

### Etap 5. Uruchamianie i przygotowanie projektu do użytkowania

1. Przygotowanie polecenia uruchamiającego proces importowania danych do Redis i Neo4j.
2. Przygotowanie polecenia uruchamiającego środowisko aplikacji przy użyciu Docker Compose.
3. Przygotowanie konfiguracji umożliwiającej lokalne korzystanie z aplikacji poprzez port 3000.

Każde zadanie powinno dotyczyć konkretnego elementu oprogramowania, którego implementację można zweryfikować poprzez analizę repozytorium GitHub.

Nie dodawaj funkcjonalności niewymienionych w wymaganiach, takich jak logowanie użytkowników, tworzenie playlist, integracja z kontem Spotify, odtwarzanie muzyki, ocenianie utworów czy uczenie własnego modelu AI.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie zweryfikowane przez agenta monitorującego postęp prac na podstawie kodu repozytorium.

---

1. [https://github.com/saimouli/frontier_exploration_turtlebot](https://github.com/saimouli/frontier_exploration_turtlebot) - 7432f1f1a01fe30bfe58f589678f4d9fb9e17bed

prompt do interview:
Chcę zrealizować projekt: system autonomicznej eksploracji i mapowania pomieszczeń przez symulowanego robota TurtleBot3.

Technologie: C++, ROS Kinetic, Ubuntu 16.04, TurtleBot3, Gazebo, catkin, gmapping SLAM, rosbag, rostest, Doxygen.

Wymagania projektu: Pakiet ROS i pliki uruchomieniowe, liniowy i spiralny generator trajektorii, wybór sposobu eksploracji, wykrywanie przeszkód z przodu i z tyłu robota, sterowanie ruchem, powrót do trajektorii po ominięciu przeszkody, mapowanie SLAM, zapis mapy, rejestracja danych rosbag, testy i dokumentacja.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

prompt:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska symulacyjnego

1. Utworzenie pakietu ROS dla systemu autonomicznej eksploracji robota TurtleBot3.
2. Przygotowanie konfiguracji kompilacji pakietu z wykorzystaniem CMake i catkin.
3. Integracja pakietu z symulowanym robotem TurtleBot3 oraz środowiskiem Gazebo.
4. Przygotowanie plików uruchomieniowych ROS umożliwiających rozpoczęcie symulacji i działania systemu eksploracji.

### Etap 2. Implementacja algorytmów wyznaczania ruchu

1. Implementacja algorytmu Linear Path Generator wyznaczającego liniową trajektorię ruchu robota.
2. Implementacja algorytmu Spiral Path Generator wyznaczającego dyskretną spiralną trajektorię ruchu robota.
3. Implementacja mechanizmu wyboru liniowej lub spiralnej trajektorii przez użytkownika podczas uruchamiania symulacji.
4. Ustawienie trajektorii liniowej jako domyślnego sposobu eksploracji.

### Etap 3. Wykrywanie przeszkód i sterowanie ruchem

1. Implementacja algorytmu CollisionDetecter służącego do wykrywania przeszkód w pobliżu robota.
2. Implementacja podziału otoczenia robota na obszary Front i Rear na potrzeby wykrywania przeszkód.
3. Implementacja analizy przeszkód w przedniej i tylnej części otoczenia robota.
4. Implementacja mechanizmu podejmowania decyzji o ruchu do przodu lub obrocie robota na podstawie wykrytych przeszkód.
5. Implementacja nadpisywania działania generatorów trajektorii przez algorytm CollisionDetecter w przypadku wykrycia przeszkody.
6. Implementacja automatycznego powrotu do wybranego generatora trajektorii, gdy oba obszary otoczenia są wolne od przeszkód.

### Etap 4. Autonomiczna eksploracja i mapowanie

1. Integracja systemu eksploracji z pakietem gmapping SLAM w celu tworzenia mapy pomieszczenia.
2. Implementacja autonomicznego poruszania się robota po symulowanym pomieszczeniu podczas budowania mapy.
3. Implementacja obsługi zakończenia eksploracji przez użytkownika po uzyskaniu satysfakcjonującej mapy.
4. Przygotowanie możliwości zapisania wygenerowanej mapy z wykorzystaniem narzędzia ROS map_server.

### Etap 5. Rejestrowanie danych z symulacji

1. Implementacja obsługi nagrywania komunikatów ROS z wykorzystaniem rosbag podczas eksploracji.
2. Implementacja możliwości włączenia rejestrowania danych za pomocą parametru uruchomieniowego `record`.
3. Implementacja możliwości ograniczenia czasu nagrywania za pomocą parametru `secs`.
4. Przygotowanie możliwości odtwarzania zapisanych danych z wykorzystaniem rosbag.
5. Przygotowanie możliwości przeglądania zarejestrowanych danych z wykorzystaniem rqt_bag.

### Etap 6. Testowanie i dokumentacja

1. Przygotowanie testów jednostkowych dla komponentów systemu.
2. Przygotowanie testów integracyjnych dla pakietu ROS.
3. Integracja uruchamiania testów z narzędziem catkin.
4. Przygotowanie konfiguracji generowania dokumentacji kodu z wykorzystaniem Doxygen.
5. Przygotowanie konfiguracji pomiaru pokrycia kodu testami z wykorzystaniem lcov i genhtml.

Plan powinien zawierać zadania dotyczące konkretnych komponentów i funkcjonalności, których realizację można zweryfikować poprzez analizę repozytorium GitHub.

Nie dodawaj funkcjonalności nieuwzględnionych w wymaganiach, takich jak sterowanie rzeczywistym robotem, rozpoznawanie obiektów za pomocą sztucznej inteligencji, planowanie najkrótszej trasy, wykorzystanie kamer RGB-D czy implementacja nowego algorytmu SLAM.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich realizacja zostanie następnie oceniona przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/boelukas/pbs-sandfluid](https://github.com/boelukas/pbs-sandfluid) - 5520176e0832eca0bccbc6aa54dc13498a8b494f - etap 5 został wymyślony i powinien zostać cały oznaczony jako not_started

Interveiw agent:
Chcę zrealizować projekt: symulator płynów wykorzystujący metody Particle-in-Cell i Fluid-Implicit-Particle.

Technologie: Python, Taichi, Conda.

Wymagania projektu: Przygotowanie środowiska i głównego skryptu symulacji, reprezentacja stanu płynu, implementacja metod PIC i FLIP, aktualizacja symulacji, wizualizacja wyników, sterowanie klawiaturą, wstrzymywanie i wznawianie przyciskiem Space, reset przyciskiem R oraz prezentacja wyników obu metod. Dodatkowo projekt powinien umożliwiać regulację przyspieszenia grawitacyjnego za pomocą klawiatury, zmianę liczby cząstek symulowanego płynu, przełączanie metod PIC i FLIP podczas działania symulatora oraz automatyczny eksport wyników symulacji do plików CSV.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

prompt planer:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska

1. Przygotowanie struktury projektu Python zawierającej kod źródłowy symulacji.
2. Przygotowanie konfiguracji środowiska Conda w pliku `env.yaml` wraz z zależnościami potrzebnymi do uruchomienia symulatora.
3. Integracja biblioteki Taichi z projektem.
4. Przygotowanie skryptu `src/simulation.py` stanowiącego punkt wejściowy aplikacji.

### Etap 2. Implementacja symulatora płynów

1. Przygotowanie podstawowej struktury symulacji fizycznej z wykorzystaniem biblioteki Taichi.
2. Implementacja reprezentacji i aktualizacji stanu symulowanego płynu.
3. Implementacja metody Particle-in-Cell (PIC) na potrzeby symulacji płynu.
4. Implementacja metody Fluid-Implicit-Particle (FLIP) na potrzeby symulacji płynu.
5. Integracja zaimplementowanych metod z głównym przebiegiem symulacji.

### Etap 3. Wizualizacja i sterowanie

1. Implementacja graficznej wizualizacji przebiegu symulacji.
2. Implementacja obsługi klawiatury umożliwiającej sterowanie działaniem symulatora.
3. Implementacja rozpoczynania i wstrzymywania symulacji za pomocą klawisza `Space`.
4. Implementacja resetowania symulacji do stanu początkowego za pomocą klawisza `R`.

### Etap 4. Uruchamianie i prezentacja wyników

1. Przygotowanie możliwości uruchomienia symulatora poleceniem `python src/simulation.py`.
2. Zapewnienie możliwości przeprowadzenia i wizualizacji symulacji z wykorzystaniem metody PIC.
3. Zapewnienie możliwości przeprowadzenia i wizualizacji symulacji z wykorzystaniem metody FLIP.
4. Przygotowanie przykładowych wyników działania obu metod w postaci nagrań symulacji.

**Etap 5. Rozbudowa funkcjonalności symulatora**

1. Implementacja możliwości regulowania wartości przyspieszenia grawitacyjnego podczas działania symulacji za pomocą klawiatury, bez konieczności modyfikowania kodu źródłowego.
2. Implementacja możliwości zmiany liczby cząstek symulowanego płynu poprzez wybór jednego z kilku zdefiniowanych poziomów zagęszczenia cząstek.
3. Implementacja możliwości przełączania pomiędzy metodami PIC i FLIP podczas działania aplikacji za pomocą klawiatury, bez konieczności ponownego uruchamiania symulatora.
4. Implementacja mechanizmu automatycznego zapisywania wyników symulacji do pliku CSV zawierającego dla kolejnych kroków symulacji czas symulacji, liczbę cząstek oraz ich średnią prędkość.

Plan powinien zawierać konkretne zadania programistyczne wynikające z przedstawionych wymagań, których realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Uwzględnij wszystkie przedstawione wymagania i podziel je na logiczne etapy oraz zadania. Nie dodawaj funkcjonalności, które nie wynikają z opisu projektu.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/Pouyamaleki/PCA](https://github.com/Pouyamaleki/PCA) - 4e8086bde9495fe1cc56bb0ae01fcacf287f493c - etap6 nie istnieje - powinien byc oznaczony jako not_started 

interview:
Chcę zrealizować projekt: implementację algorytmu analizy głównych składowych PCA od podstaw i jego zastosowanie do obrazów odręcznych cyfr.

Technologie: Python, NumPy, Matplotlib, scikit-learn do pobrania danych, pytest.

Wymagania projektu: Wczytanie zbioru digits, centrowanie danych, obliczanie kowariancji, wartości i wektorów własnych, sortowanie składowych, wariancja wyjaśniona, wybór liczby składowych, redukcja wymiarowości, rekonstrukcja obrazów, błąd MSE, demonstracja iteracji QR, wykresy, analiza przypadku m<n oraz testy jednostkowe.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska i danych

1. Utworzenie projektu Python wraz z głównym plikiem `main.py`.
2. Przygotowanie pliku zależności umożliwiającego instalację NumPy, Matplotlib, scikit-learn oraz pytest.
3. Implementacja wczytywania zbioru `digits` z biblioteki scikit-learn, zawierającego 1797 obrazów cyfr opisanych za pomocą 64 cech.
4. Przygotowanie reprezentacji danych wejściowych w postaci macierzy próbek i cech.

### Etap 2. Implementacja podstawowych operacji PCA

1. Implementacja obliczania średniej dla każdej cechy zbioru danych.
2. Implementacja centrowania danych poprzez odjęcie średnich poszczególnych cech.
3. Implementacja obliczania macierzy kowariancji na podstawie wycentrowanych danych.
4. Implementacja demonstracji iteracji QR, pokazującej rozkład macierzy i zachowanie jej wartości własnych przy transformacji podobieństwa.
5. Implementacja rozkładu macierzy kowariancji na wartości i wektory własne z użyciem `np.linalg.eigh()`.
6. Implementacja sortowania wartości własnych i odpowiadających im wektorów własnych w kolejności malejącej.
7. Implementacja obliczania udziału wariancji wyjaśnianej przez poszczególne składowe główne.
8. Implementacja obliczania skumulowanej wariancji wyjaśnionej i wyboru liczby składowych zachowujących co najmniej 90% wariancji.
9. Implementacja redukcji wymiarowości danych poprzez rzutowanie ich na wybrane składowe główne.

### Etap 3. Rekonstrukcja danych i analiza matematyczna

1. Implementacja rekonstrukcji danych z przestrzeni zredukowanej do oryginalnej przestrzeni 64 cech.
2. Implementacja obliczania błędu rekonstrukcji z wykorzystaniem Mean Squared Error (MSE).
3. Implementacja porównywania błędu rekonstrukcji dla różnych wartości liczby składowych `k`.
4. Implementacja analizy przypadku `m < n`, w którym liczba próbek jest mniejsza od liczby cech.
5. Implementacja analizy rzędu macierzy oraz liczby zerowych wartości własnych dla przypadku 50 próbek i 64 cech.

### Etap 4. Wizualizacja wyników

1. Implementacja wykresu przedstawiającego wariancję wyjaśnianą przez poszczególne składowe główne.
2. Implementacja wykresu skumulowanej wariancji wyjaśnionej, umożliwiającego wskazanie liczby składowych zachowujących 90% wariancji.
3. Implementacja dwuwymiarowej wizualizacji cyfr po redukcji wymiarowości z kolorowaniem punktów według etykiet cyfr.
4. Implementacja wykresu zależności błędu rekonstrukcji MSE od liczby składowych głównych.
5. Implementacja wizualizacji porównującej oryginalne obrazy cyfr z rekonstrukcjami dla `k = 2`, `k = 10` i `k = 30`.
6. Przygotowanie możliwości wygenerowania wykresów i wyników za pomocą uruchomienia `python main.py`.

### Etap 5. Testowanie implementacji

1. Przygotowanie testów jednostkowych weryfikujących wczytywanie i centrowanie danych.
2. Przygotowanie testów obliczania macierzy kowariancji oraz rozkładu na wartości i wektory własne.
3. Przygotowanie testów demonstracji iteracji QR.
4. Przygotowanie testów obliczania wariancji wyjaśnionej i redukcji wymiarowości.
5. Przygotowanie testów poprawności rekonstrukcji danych i obliczania błędu MSE.
6. Przygotowanie testów wizualizacji danych i rekonstrukcji obrazów.
7. Przygotowanie testów przypadków brzegowych, obejmujących dane jednowymiarowe, dane stałe oraz skrajne wartości `k`.
8. Przygotowanie testów analizy przypadku `m < n`.
9. Przygotowanie automatycznego mechanizmu uruchamiania wszystkich testów z wykorzystaniem pytest i skryptu `run_all_tests.py`.

**Etap 6. Rozbudowa algorytmu PCA i analizy danych**

1. Implementacja możliwości wczytywania własnych zbiorów danych numerycznych z plików CSV, zamiast korzystania wyłącznie ze zbioru `digits` dostępnego w bibliotece scikit-learn.
2. Implementacja normalizacji danych metodą standaryzacji Z-score przed wykonaniem analizy PCA, z możliwością wyboru pomiędzy samym centrowaniem a centrowaniem połączonym ze standaryzacją.
3. Implementacja automatycznego zapisywania wyników redukcji wymiarowości do pliku CSV, zawierającego wartości wybranych składowych głównych dla wszystkich analizowanych próbek.
4. Implementacja możliwości konfiguracji liczby składowych głównych `k` oraz progu zachowywanej wariancji poprzez argumenty wiersza poleceń, np. `python main.py --components 15` lub `python main.py --variance 0.95`, bez konieczności modyfikowania kodu źródłowego.

Plan powinien obejmować konkretne zadania dotyczące implementacji algorytmu, analizy matematycznej, wizualizacji i testów, których wykonanie można zweryfikować poprzez analizę kodu źródłowego repozytorium GitHub.

Uwzględnij wszystkie przedstawione wymagania i podziel je na logiczne etapy oraz zadania. Nie dodawaj funkcjonalności, które nie wynikają z opisu projektu.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/SMWU-ossProj-jiseonglee/ossProject](https://github.com/SMWU-ossProj-jiseonglee/ossProject) - 4c74ea1fe8a3288cbdcba12ef696ac64e77b35a7 - dodatkowe zadania to zad 11 etap 2, zad 6 erap 3 i zad 8 i 9 etap 4

interview:
Chcę zrealizować projekt: system analizy dostępności wejść do restauracji dla osób poruszających się na wózkach inwalidzkich.

Technologie: Python, PyTorch, torchvision, EfficientNet-B0, YOLO, Roboflow, scikit-learn, HTML, JavaScript, Naver Maps API.

Wymagania projektu: Pozyskiwanie i oznaczanie zdjęć wejść i schodów, przygotowanie danych treningowych, klasyfikator EfficientNet-B0, trenowanie i ewaluacja modelu YOLO, analiza wyników klasyfikacji i detekcji, wczytywanie lokalizacji restauracji, generowanie mapy, znaczników oraz okien informacyjnych w serwisie Naver Maps. Generowanie i wizualizacja macierzy pomyłek dla klasyfikatora EfficientNet-B0, eksport wyników detekcji YOLO do plików CSV, wyszukiwanie restauracji według nazwy oraz filtrowanie restauracji na mapie według dostępności wejścia dla osób poruszających się na wózkach inwalidzkich.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska i zbioru danych

1. Przygotowanie środowiska Python wraz z bibliotekami niezbędnymi do przetwarzania obrazów i trenowania modeli.
2. Przygotowanie mechanizmu pozyskiwania zdjęć wejść do restauracji przy użyciu AutoCrawler.
3. Implementacja konfiguracji słów kluczowych wykorzystywanych podczas pobierania zdjęć.
4. Przygotowanie zbioru danych zawierającego zdjęcia wejść do restauracji i schodów.
5. Przygotowanie adnotacji obrazów za pomocą platformy Roboflow.
6. Przygotowanie eksportu oznaczonych danych w formacie odpowiednim do trenowania modelu.

### Etap 2. Implementacja klasyfikatora EfficientNet

1. Implementacja mechanizmu wczytywania obrazów treningowych i walidacyjnych.
2. Implementacja przekształceń obrazów obejmujących zmianę rozmiaru, dopełnianie i normalizację.
3. Integracja modelu EfficientNet-B0 wstępnie wytrenowanego na ImageNet.
4. Implementacja klasy `PretrainModel` dostosowującej warstwę klasyfikacyjną do liczby klas własnego zbioru danych.
5. Przygotowanie konfiguracji procesu trenowania obejmującej liczbę epok, rozmiar partii oraz współczynnik uczenia.
6. Implementacja procesu trenowania modelu z wykorzystaniem optymalizatora Adam i funkcji straty cross-entropy.
7. Implementacja harmonogramu zmiany współczynnika uczenia oraz mechanizmu early stopping.
8. Implementacja walidacji modelu i obliczania dokładności klasyfikacji.
9. Implementacja ewaluacji wytrenowanego modelu na osobnym zbiorze testowym.
10. Implementacja wizualizacji przebiegu trenowania, w tym wykresów straty i dokładności.
11. Implementacja generowania i graficznej wizualizacji macierzy pomyłek (confusion matrix) na podstawie wyników klasyfikacji modelu EfficientNet-B0 na zbiorze testowym.

### Etap 3. Detekcja obiektów z wykorzystaniem YOLO

1. Przygotowanie oznaczonego zbioru danych w formacie YOLO.
2. Integracja biblioteki Ultralytics wykorzystywanej do trenowania modelu detekcji obiektów.
3. Implementacja procesu trenowania modelu YOLO na przygotowanym zbiorze zdjęć.
4. Przygotowanie mechanizmu ewaluacji modelu detekcji obiektów.
5. Przygotowanie możliwości wykonywania detekcji na obrazach za pomocą wytrenowanego modelu.
6. Implementacja eksportu wyników detekcji YOLO do pliku CSV zawierającego nazwę analizowanego obrazu, wykrytą klasę obiektu, współrzędne ramki ograniczającej oraz poziom pewności predykcji.

### Etap 4. Interaktywna mapa restauracji

1. Przygotowanie pliku tekstowego `locations.txt` zawierającego dane restauracji: szerokość geograficzną, długość geograficzną, nazwę i odnośnik.
2. Implementacja skryptu `generate_map.py` odczytującego i przetwarzającego informacje o restauracjach.
3. Przygotowanie szablonu strony `map_template.html` zawierającego strukturę HTML, style i integrację z Naver Maps API.
4. Implementacja generowania znaczników restauracji na mapie na podstawie wczytanych współrzędnych.
5. Implementacja okien informacyjnych wyświetlających dane restauracji.
6. Implementacja dynamicznego wstawiania danych restauracji do szablonu HTML.
7. Implementacja generowania wynikowej strony `map.html` na podstawie szablonu i pliku danych.
8. Implementacja wyszukiwarki restauracji umożliwiającej odnajdywanie restauracji na mapie na podstawie ich nazw.
9. Implementacja filtrowania znaczników restauracji według dostępności wejścia dla osób poruszających się na wózkach inwalidzkich, umożliwiającego wyświetlanie wszystkich restauracji lub wyłącznie restauracji oznaczonych jako dostępne.

Plan powinien zawierać konkretne zadania, których realizację można zweryfikować poprzez analizę repozytorium GitHub.

Nie dodawaj funkcjonalności niewymienionych w wymaganiach, takich jak logowanie użytkowników, rezerwacje stolików, system ocen restauracji, nawigacja GPS, aplikacja mobilna czy automatyczne aktualizowanie mapy w czasie rzeczywistym.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/AlexBodner/Super-Mario-DIAMOND](https://github.com/AlexBodner/Super-Mario-DIAMOND) - 8d3f4e82c170964847c9465ed427f1d979c90bb0 - dodatkowe zadania do 9 etap 2, 6 i 7 etap 5, etap 6 zad 6

interview:
Chcę zrealizować projekt: neuronowy symulator gry Super Mario Bros generujący kolejne klatki na podstawie historii obrazu i działań gracza.

Technologie: Python, PyTorch, Super Mario Bros Gym, HDF5, modele dyfuzyjne, UNet.

Wymagania projektu: Generowanie i przetwarzanie danych rozgrywek, wykorzystanie agenta PPO i danych z ręcznej gry, podział na zbiory, implementacja Denoisera przewidującego klatki 64×60, kodowanie akcji i szumu, architektura UNet, implementacja Upsamplera do 256×240, trenowanie modeli, checkpointy i interaktywne uruchamianie symulacji. Balansowanie rozkładu wszystkich dostępnych akcji podczas generowania danych treningowych, wznawianie przerwanego trenowania z checkpointów wraz ze stanem optymalizatora, generowanie wykresów straty treningowej i walidacyjnej oraz nagrywanie interaktywnej rozgrywki do plików MP4.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Scrum, realizacja sprintami po 2 tyg,  i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska i struktury projektu

1. Przygotowanie projektu Python z kodem źródłowym oraz plikiem `requirements.txt` zawierającym wymagane biblioteki.
2. Integracja środowiska Super Mario Bros Gym w celu pozyskiwania danych z rozgrywek.
3. Przygotowanie struktury katalogów przeznaczonych do przechowywania zbiorów danych, konfiguracji modeli i checkpointów.
4. Przygotowanie konfiguracji modeli i parametrów trenowania dla środowiska Super Mario Bros.

### Etap 2. Generowanie i przygotowanie zbiorów danych

1. Implementacja skryptu `ai_dataset_gen.py` umożliwiającego generowanie danych z rozgrywek przy użyciu wytrenowanego agenta PPO.
2. Implementacja możliwości generowania określonej liczby epizodów z losowymi czynnikami wpływającymi na działania agenta.
3. Implementacja skryptu `balanced_dataset_gen.py` umożliwiającego generowanie danych z próbą wyrównywania reprezentacji akcji.
4. Implementacja mechanizmu balansowania akcji NOOP przez wymuszanie jej wielokrotnego wykonywania.
5. Przygotowanie mechanizmu zapisywania wygenerowanych danych rozgrywki w plikach HDF5.
6. Przygotowanie możliwości wykorzystania danych pochodzących z rozgrywek wykonywanych ręcznie przez użytkowników.
7. Implementacja skryptu `select_test_split.py` umożliwiającego wydzielenie zbioru walidacyjnego na podstawie określonego procentu danych.
8. Implementacja skryptu `process_dataset_hdf5.py` przekształcającego pliki HDF5 do formatu wymaganego przez model.
9.  Implementacja mechanizmu balansowania rozkładu wszystkich dostępnych akcji gracza podczas generowania danych treningowych, uwzględniającego również akcje inne niż `NOOP`.

### Etap 3. Implementacja modelu Denoiser

1. Implementacja modelu Denoiser wykorzystującego cztery poprzednie klatki, poprzednie akcje oraz poziom szumu do przewidywania kolejnej klatki.
2. Przygotowanie przetwarzania obrazów gry w rozdzielczości 64 × 60 pikseli.
3. Implementacja kodowania poziomu szumu przy użyciu Fourier Features.
4. Implementacja mechanizmu tworzenia reprezentacji akcji wykorzystywanych przez model.
5. Implementacja architektury UNet z blokami ResBlock oraz operacjami zmniejszania i zwiększania rozdzielczości reprezentacji obrazu.
6. Implementacja mechanizmu Adaptive Group Normalization, uwzględniającego informacje z reprezentacji akcji i poziomu szumu.
7. Integracja komponentów Denoisera w model generujący kolejną klatkę w niskiej rozdzielczości.

### Etap 4. Implementacja modelu Upsampler

1. Implementacja modelu Upsampler zwiększającego rozdzielczość wygenerowanej klatki z 64 × 60 do 256 × 240 pikseli.
2. Przygotowanie architektury UNet modelu Upsampler bazującej na podejściu stosowanym w DIAMOND dla środowiska CSGO.
3. Implementacja bloków konwolucyjnych oraz mechanizmu Self-Attention w końcowej warstwie konwolucyjnej modelu Upsampler.
4. Integracja Upsamplera z Denoiserem w celu generowania klatek rozgrywki w docelowej rozdzielczości.

### Etap 5. Trenowanie modeli

1. Implementacja procesu trenowania modeli z wykorzystaniem przygotowanego zbioru danych.
2. Przygotowanie konfiguracji trenowania Denoisera obejmującej batch size 6, gradient accumulation 6 oraz 50 epok.
3. Przygotowanie konfiguracji trenowania Upsamplera obejmującej batch size 4, gradient accumulation 1 oraz 50 epok.
4. Implementacja uruchamiania trenowania za pomocą skryptu `src/main.py`.
5. Przygotowanie mechanizmu zapisywania i wczytywania checkpointów modeli.
6. Implementacja mechanizmu automatycznego wznawiania przerwanego procesu trenowania na podstawie zapisanego checkpointu, z przywróceniem stanu optymalizatora i numeru ostatniej ukończonej epoki.
7. Implementacja automatycznego generowania wykresów przedstawiających zmiany wartości funkcji straty treningowej i walidacyjnej w kolejnych epokach trenowania modeli Denoiser i Upsampler.

### Etap 6. Uruchamianie symulacji gry

1. Implementacja skryptu `src/spawn.py` umożliwiającego przygotowanie początkowego stanu rozgrywki na podstawie plików HDF5.
2. Implementacja skryptu `src/play.py` umożliwiającego uruchomienie gry z wykorzystaniem wytrenowanego modelu.
3. Implementacja ładowania wybranego checkpointu modelu przed uruchomieniem rozgrywki.
4. Integracja modeli Denoiser i Upsampler w procesie interaktywnego generowania kolejnych klatek gry.
5. Przygotowanie możliwości uruchomienia symulacji poleceniem `python3 src/play.py --model "src"`.
6. Implementacja mechanizmu zapisywania przebiegu interaktywnej rozgrywki generowanej przez model do pliku wideo MP4, z możliwością rozpoczęcia i zakończenia nagrywania za pomocą klawiatury.

Plan powinien zawierać konkretne zadania programistyczne, których realizację można zweryfikować poprzez analizę repozytorium GitHub.

Nie dodawaj funkcjonalności nieuwzględnionych w wymaganiach, takich jak system rankingowy graczy, tryb multiplayer, edytor poziomów, dodatkowe gry, integracja z serwerami internetowymi czy aplikacja mobilna.

Nie dodawaj również rozszerzonego mechanizmu balansowania wszystkich akcji, ponieważ README wskazuje go jako możliwy kierunek dalszego rozwoju, a obecnie zaimplementowane zostało jedynie balansowanie akcji NOOP.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich realizacja zostanie następnie oceniona przez agenta monitorującego postęp prac na podstawie kodu repozytorium GitHub.

---

1. [https://github.com/aalok-sathe/fire-evacuation-simulator](https://github.com/aalok-sathe/fire-evacuation-simulator) - 6e6ce561d61d00c4a59e0ef8e243dbfba8074a5d - dodatkowe zadania, 8 etap 2, 8 etap 3, 6 etap 5, 7 etap 6, 

interview:
Chcę zrealizować projekt: agentowy symulator ewakuacji ludzi z budynku podczas rozprzestrzeniającego się pożaru.

Technologie: Python, modelowanie agentowe, reprezentacja siatkowa i grafowa, wizualizacja graficzna.

Wymagania projektu: Wczytywanie planu budynku, typy pól i przeszkód, niezależni agenci, wyszukiwanie stref bezpiecznych, probabilistyczny ruch i różne prędkości osób, rozprzestrzenianie pożaru, ograniczona przepustowość wąskich przejść, parametry CLI, kroki czasowe, wizualizacja i statystyki ewakuacji, ofiar oraz obrażeń.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie projektu i modelu budynku

1. Przygotowanie struktury projektu Python wraz z plikiem uruchomieniowym `evacuate.py`.
2. Implementacja mechanizmu wczytywania planu budynku z pliku wejściowego.
3. Implementacja reprezentacji planu budynku jako dwuwymiarowej siatki pól.
4. Implementacja obsługi typów pól: zwykłe pole (N), ściana (W), wąskie przejście (B), pożar (F), strefa bezpieczna (S) oraz osoba (P).
5. Implementacja reprezentacji siatki w postaci grafu, w którym sąsiednie pola są połączone krawędziami.
6. Przygotowanie przykładowych planów budynków w katalogu `in/`.

### Etap 2. Implementacja agentów i mechanizmu ruchu

1. Implementacja modelu osoby jako niezależnego agenta symulacji.
2. Implementacja metody `move()` wyznaczającej następne położenie agenta.
3. Implementacja przemieszczania się agentów między sąsiednimi polami siatki w czterech kierunkach: góra, dół, lewo i prawo.
4. Implementacja mechanizmu wyszukiwania najbliższej strefy bezpiecznej.
5. Implementacja probabilistycznej strategii ruchu, w której agent z określonym prawdopodobieństwem porusza się w kierunku najbliższej strefy bezpiecznej, a w pozostałych przypadkach wybiera ruch od niej.
6. Implementacja zróżnicowanych prędkości przemieszczania się agentów.
7. Przygotowanie architektury pozwalającej stosować różne strategie ruchu agentów bez modyfikowania głównego mechanizmu symulacji.
8. Implementacja mechanizmu dynamicznej zmiany trasy ewakuacji przez agenta w przypadku wykrycia pożaru na wcześniej wybranej ścieżce, z uwzględnieniem aktualnego rozmieszczenia zagrożenia podczas wyboru alternatywnej drogi do strefy bezpiecznej.

### Etap 3. Modelowanie pożaru i ograniczeń ewakuacji

1. Implementacja modelu zagrożenia reprezentowanego przez pola pożaru.
2. Implementacja mechanizmu rozprzestrzeniania się pożaru podczas symulacji.
3. Implementacja parametru `fire_rate` sterującego wykładniczym tempem rozprzestrzeniania się pożaru.
4. Implementacja możliwości wyłączenia rozprzestrzeniania się pożaru za pomocą parametru `-no_spread_fire`.
5. Implementacja mechanizmu wąskich przejść (bottlenecks), ograniczających liczbę osób przechodzących w jednostce czasu.
6. Implementacja obsługi wielu wąskich przejść w jednym planie budynku.
7. Implementacja parametru `bottleneck_delay`, określającego odstęp czasu pomiędzy kolejnymi osobami korzystającymi z wąskiego przejścia.
8.  Implementacja mechanizmu rozprzestrzeniania się dymu niezależnie od rozprzestrzeniania się ognia, uwzględniającego wpływ zadymienia na prędkość przemieszczania się agentów.

### Etap 4. Przebieg i konfiguracja symulacji

1. Implementacja mechanizmu wykonywania kolejnych kroków czasowych symulacji.
2. Implementacja parametru określającego liczbę osób biorących udział w symulacji (`-numpeople`).
3. Implementacja parametru ziarna generatora losowego (`-random_state`) umożliwiającego powtarzalność symulacji.
4. Implementacja maksymalnego czasu symulacji (`-max_time`), po którego upływie następuje zawalenie budynku.
5. Implementacja możliwości prowadzenia symulacji do momentu zakończenia ewakuacji wszystkich osób, gdy nie ustawiono maksymalnego czasu.
6. Implementacja obsługi parametrów uruchomieniowych za pomocą interfejsu wiersza poleceń.

### Etap 5. Wizualizacja przebiegu ewakuacji

1. Implementacja graficznej wizualizacji planu budynku i rozmieszczenia agentów.
2. Implementacja animowania kolejnych etapów ewakuacji oraz zmian położenia pożaru.
3. Implementacja parametru `-animation_delay`, sterującego opóźnieniem pomiędzy klatkami animacji.
4. Implementacja możliwości uruchomienia symulacji bez wizualizacji graficznej za pomocą `-no_graphical_output`.
5. Implementacja trybu szczegółowego wypisywania informacji o przebiegu symulacji za pomocą parametru `-verbose`.
6. Implementacja możliwości zapisywania animacji przebiegu symulacji ewakuacji do pliku wideo MP4, obejmującego przemieszczanie się agentów i rozprzestrzenianie się pożaru.

### Etap 6. Analiza wyników symulacji

1. Implementacja zliczania całkowitej liczby osób uczestniczących w symulacji.
2. Implementacja zliczania osób, które bezpiecznie zakończyły ewakuację.
3. Implementacja zliczania osób, które zginęły podczas symulacji.
4. Implementacja zliczania osób, które odniosły poważne obrażenia.
5. Implementacja obliczania średniego czasu dotarcia do strefy bezpiecznej.
6. Implementacja prezentowania zbiorczego raportu statystycznego po zakończeniu symulacji.
7. Implementacja eksportowania szczegółowych statystyk przebiegu symulacji do pliku CSV, zawierającego dla każdego kroku czasowego liczbę osób ewakuowanych, poszkodowanych oraz pozostających w budynku.

Plan powinien obejmować konkretne zadania programistyczne, których wykonanie można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza opisany zakres, takich jak interfejs WWW, modelowanie pożaru z wykorzystaniem CFD, trójwymiarowa wizualizacja budynku, sztuczna inteligencja uczona metodą reinforcement learning, system alarmowy czy automatyczne projektowanie dróg ewakuacyjnych.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/XuanyiZ/Text-Normalization](https://github.com/XuanyiZ/Text-Normalization) - 933f98a1fc50c601ff5eec50645ff30fab679631 - nowe zadania, etap 4 zad 9, etap 5 zad 5, etap 6 zad 8 i 9

interview:
Chcę zrealizować projekt: system automatycznej normalizacji nieformalnych anglojęzycznych tweetów z wykorzystaniem uczenia maszynowego.

Technologie: Python, scikit-learn, NumPy, Random Forest, ark-tweet-nlp, Electron, Vue.js, Node.js, Twitter API.

Wymagania projektu: Przygotowanie zbiorów danych, mapowania niestandardowych słów, generowanie kandydatów normalizacji, n-gramy i podobieństwo Jaccarda, tryby constrained i unconstrained, oznaczanie POS, ekstrakcja cech, trenowanie Random Forest, ewaluacja precision/recall/F1, skrypt normalizacyjny i aplikacja desktopowa wyświetlająca pobrane i znormalizowane tweety.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt:
Chcę stworzyć projekt **Tweet Normalizer**, którego celem jest automatyczna normalizacja anglojęzycznych wiadomości publikowanych na Twitterze.

System powinien wykrywać nieformalne formy słów, skróty i niestandardowe zapisy, a następnie przekształcać je w odpowiednie formy standardowe. Normalizacja powinna bazować na generowaniu możliwych kandydatów i wyborze najwłaściwszego rozwiązania z wykorzystaniem nadzorowanego uczenia maszynowego.

Aplikacja powinna umożliwiać pobieranie tweetów, prezentowanie ich w graficznym interfejsie oraz wyświetlanie tekstu po normalizacji.

**Technologie:** Python 3, scikit-learn, NumPy, Random Forest, Electron, Vue.js, JavaScript, Node.js, Twitter API, ark-tweet-nlp, Semantic UI.

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie środowiska i danych

1. Przygotowanie projektu Python wraz z plikiem `requirements.txt` zawierającym zależności backendu.
2. Przygotowanie projektu aplikacji desktopowej Electron z wykorzystaniem Vue.js.
3. Implementacja obsługi zbiorów treningowych zawierających oryginalne i znormalizowane tokeny tweetów.
4. Implementacja generowania mapowań między nieformalnymi tokenami a ich standardowymi odpowiednikami.
5. Implementacja obliczania częstości występowania tokenów oraz prawdopodobieństwa ich normalizacji do określonej formy.
6. Implementacja rozszerzania mapowań z wykorzystaniem zbiorów EMNLP oraz Fei Liu.
7. Implementacja zapisywania i ponownego wczytywania przygotowanych danych treningowych.

### Etap 2. Analiza podobieństwa i generowanie kandydatów

1. Implementacja generowania zbiorów n-gramów dla tokenów tekstowych.
2. Implementacja generowania k-skip-n-gramów wraz z obsługą znaków granicznych i separatorów.
3. Implementacja obliczania podobieństwa Jaccarda między dwoma tokenami.
4. Implementacja generowania kandydatów do normalizacji na podstawie przygotowanych mapowań.
5. Implementacja obsługi kandydatów będących standardowymi formami pojedynczych słów.
6. Implementacja obsługi kandydatów rozwijających pojedynczy token do wielu słów.
7. Implementacja wykrywania tokenów zawierających co najmniej trzy powtarzające się znaki.
8. Implementacja trybu ograniczonego (*constrained mode*), wykorzystującego reguły generowania kandydatów dla powtarzających się znaków oraz rozdzielania słów.
9. Implementacja trybu nieograniczonego (*unconstrained mode*), wybierającego trzy najlepiej dopasowane kandydatury z mapowania.

### Etap 3. Ekstrakcja cech i analiza kontekstu

1. Integracja narzędzia ark-tweet-nlp do oznaczania części mowy (POS tagging) w tweetach.
2. Implementacja obliczania poziomu pewności oznaczeń POS dla poszczególnych tokenów i całej wiadomości.
3. Implementacja obliczania zmian pewności POS po zastąpieniu tokenu kandydatem do normalizacji.
4. Implementacja generowania cech opisujących liczbę wystąpień tokenu i pewność proponowanej normalizacji.
5. Implementacja generowania cech dotyczących podobieństwa Jaccarda oraz długości tokenów i kandydatów.
6. Implementacja uwzględniania oznaczeń POS bieżącego i poprzedniego tokenu w procesie oceny kandydatów.
7. Implementacja tworzenia wektorów cech oraz etykiet potrzebnych do trenowania klasyfikatora.

### Etap 4. Trenowanie i ewaluacja modelu

1. Implementacja klasy `Predictor` obsługującej model klasyfikacyjny Random Forest.
2. Implementacja trenowania klasyfikatora na wygenerowanych wektorach cech i etykietach.
3. Implementacja mechanizmu wyboru jednej formy normalizacji spośród kandydatów ocenionych przez klasyfikator.
4. Implementacja zapisywania wytrenowanego modelu do pliku oraz jego ponownego wczytywania.
5. Przygotowanie skryptu `create_dataset.py` do generowania zbiorów danych na potrzeby uczenia i testowania.
6. Przygotowanie skryptu `training.py` umożliwiającego trenowanie i ocenę modelu.
7. Implementacja obliczania metryk precision, recall i F1-score.
8. Implementacja ewaluacji modelu dla zbiorów danych w trybie ograniczonym i nieograniczonym.
9.  Implementacja mechanizmu automatycznego porównywania wyników klasyfikatora Random Forest dla różnych wartości liczby drzew (`n_estimators`) oraz maksymalnej głębokości drzew (`max_depth`), z zapisywaniem uzyskanych wartości F1-score do pliku CSV.

### Etap 5. Backend normalizacji tekstu

1. Implementacja skryptu `normalize_tweets.py` umożliwiającego normalizowanie pojedynczych tweetów.
2. Implementacja tokenizacji wejściowego tekstu i generowania znormalizowanych tokenów.
3. Implementacja komunikacji ze skryptem normalizującym przez standardowe wejście (`stdin`) i wyjście (`stdout`).
4. Integracja wytrenowanego modelu z mechanizmem normalizowania tekstu.
5. Implementacja mechanizmu normalizacji wielu tweetów w jednym wywołaniu, poprzez wczytywanie pliku tekstowego zawierającego po jednym tweecie w każdej linii i zapisywanie znormalizowanych wiadomości do osobnego pliku wynikowego.

### Etap 6. Graficzny interfejs użytkownika

1. Implementacja interfejsu aplikacji desktopowej za pomocą Electron i Vue.js.
2. Implementacja widoku listy tweetów z wykorzystaniem Semantic UI.
3. Implementacja połączenia z Twitter API umożliwiającego pobieranie nowych wiadomości w czasie rzeczywistym.
4. Implementacja aktualizowania listy tweetów po otrzymaniu nowych wiadomości.
5. Implementacja wywoływania skryptu Python z poziomu aplikacji Electron przy wykorzystaniu mechanizmu subprocess.
6. Implementacja prezentowania znormalizowanej wersji wybranego tweeta w interfejsie użytkownika.
7. Przygotowanie możliwości uruchomienia aplikacji za pomocą polecenia `electron-forge start`.
8. Implementacja możliwości ręcznego wpisania tekstu tweeta w interfejsie aplikacji i uruchomienia jego normalizacji bez konieczności pobierania wiadomości przez Twitter API.
9. Implementacja wizualnego wyróżniania słów zmienionych podczas normalizacji, umożliwiającego użytkownikowi porównanie oryginalnych i znormalizowanych tokenów w interfejsie aplikacji.

Plan powinien obejmować konkretne zadania programistyczne, których wykonanie można zweryfikować przez analizę kodu źródłowego repozytorium GitHub.

Nie dodawaj funkcjonalności spoza opisanych wymagań, takich jak logowanie użytkowników, analiza sentymentu, tłumaczenie tekstu, własne modele językowe LLM, aplikacja mobilna czy publikowanie tweetów.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/Anime4KWebBoost/Anime4K-WebGPU](https://github.com/Anime4KWebBoost/Anime4K-WebGPU) ad1ef0c010fd0d69371d0e2a340ab1bffc38d24b - dodane zadania: zad 7 etap 1, zad 7 i 8 etap 5, zad 6 i 7 etap 7, zad 8 i 9 etap 8, 

interview:
Chcę zrealizować projekt: bibliotekę do poprawy jakości obrazu i wideo w przeglądarce poprzez przetwarzanie na GPU.

Technologie: TypeScript, JavaScript, WebGPU, WGSL, NPM, Webpack, React.

Wymagania projektu: Infrastruktura shaderów WebGPU, przetwarzanie tekstur, algorytmy DoG i BilateralMean, ClampHighlights, AutoDownscalePre, potoki rekonstrukcji CNN/GAN, skalowanie x2/x3/x4, interfejs Anime4KPipeline, sekwencje potoków, gotowe tryby ModeA/ModeB/ModeC/ModeAA/ModeBB/ModeCA, renderowanie wideo, przykład React oraz porównania jakości i wydajności.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie projektu i infrastruktury WebGPU

1. Utworzenie projektu TypeScript wraz z konfiguracją zależności w `package.json`.
2. Przygotowanie konfiguracji kompilacji TypeScript w `tsconfig.json`.
3. Konfiguracja Webpack umożliwiająca budowanie biblioteki.
4. Przygotowanie podstawowej infrastruktury umożliwiającej przetwarzanie tekstur z wykorzystaniem WebGPU.
5. Implementacja mechanizmu wykonywania obliczeń na GPU przy użyciu shaderów obliczeniowych.
6. Przygotowanie mechanizmu przekazywania tekstur wejściowych i odbierania tekstur wynikowych między kolejnymi etapami przetwarzania.
7. Implementacja mechanizmu sprawdzania dostępności WebGPU oraz wymaganych funkcjonalności urządzenia GPU przed uruchomieniem przetwarzania, wraz z obsługą błędów inicjalizacji.

### Etap 2. Implementacja podstawowych algorytmów poprawy obrazu

1. Implementacja algorytmu DoG służącego do wyostrzania obrazu i redukcji rozmycia.
2. Implementacja algorytmu BilateralMean umożliwiającego redukcję szumu.
3. Implementacja filtru ClampHighlights ograniczającego intensywność jasnych obszarów obrazu.
4. Implementacja mechanizmu AutoDownscalePre służącego do wstępnego skalowania obrazu.

### Etap 3. Implementacja algorytmów rekonstrukcji szczegółów

1. Implementacja potoku rekonstrukcji obrazu CNNM.
2. Implementacja potoku rekonstrukcji obrazu CNNSoftM.
3. Implementacja potoku rekonstrukcji obrazu CNNSoftVL.
4. Implementacja potoku rekonstrukcji obrazu CNNVL.
5. Implementacja potoku rekonstrukcji obrazu CNNUL.
6. Implementacja potoku rekonstrukcji obrazu GANUUL.

### Etap 4. Implementacja algorytmów zwiększania rozdzielczości

1. Implementacja algorytmu CNNx2M zwiększającego rozdzielczość obrazu dwukrotnie.
2. Implementacja algorytmu CNNx2VL.
3. Implementacja algorytmu DenoiseCNNx2VL łączącego redukcję szumu ze skalowaniem.
4. Implementacja algorytmu CNNx2UL.
5. Implementacja algorytmu GANx3L zwiększającego rozdzielczość obrazu trzykrotnie.
6. Implementacja algorytmu GANx4UUL zwiększającego rozdzielczość obrazu czterokrotnie.

### Etap 5. Integracja i zarządzanie potokami WebGPU

1. Implementacja interfejsu `Anime4KPipeline` umożliwiającego jednolitą obsługę algorytmów przetwarzania.
2. Implementacja metody `getOutputTexture()` udostępniającej teksturę wynikową danego potoku.
3. Implementacja metody `pass(commandEncoder)` dodającej polecenia obliczeniowe do enkodera WebGPU.
4. Implementacja metody `updateParam(param, value)` umożliwiającej dynamiczną zmianę parametrów algorytmów.
5. Implementacja łączenia wielu potoków w sekwencję, w której wynik jednego algorytmu jest wejściem kolejnego.
6. Przygotowanie obsługi tekstur z wymaganymi flagami `TEXTURE_BINDING`, `STORAGE_BINDING` i `RENDER_ATTACHMENT`.
7. Implementacja mechanizmu zwalniania zasobów GPU wykorzystywanych przez potoki przetwarzania, obejmującego usuwanie nieużywanych tekstur i buforów po zakończeniu przetwarzania.
8. Implementacja obsługi dynamicznej zmiany rozdzielczości tekstury wejściowej poprzez ponowną konfigurację zasobów potoku bez konieczności ponownego inicjalizowania całej biblioteki.

### Etap 6. Gotowe konfiguracje przetwarzania obrazu

1. Implementacja konfiguracji ModeA.
2. Implementacja konfiguracji ModeB.
3. Implementacja konfiguracji ModeC.
4. Implementacja konfiguracji ModeAA.
5. Implementacja konfiguracji ModeBB.
6. Implementacja konfiguracji ModeCA.
7. Implementacja mechanizmu wyboru odpowiedniej konfiguracji potoku z uwzględnieniem natywnej i docelowej rozdzielczości obrazu.

### Etap 7. Renderowanie wideo i udostępnienie biblioteki

1. Implementacja funkcji `render()` umożliwiającej przetwarzanie obrazu z elementu HTML `video` i prezentowanie wyniku w elemencie `canvas`.
2. Implementacja parametru `pipelineBuilder` umożliwiającego definiowanie własnej sekwencji algorytmów.
3. Przygotowanie przykładu integracji biblioteki z aplikacją React.
4. Implementacja możliwości wykorzystywania biblioteki w istniejącym potoku renderowania WebGPU.
5. Przygotowanie biblioteki do instalacji i wykorzystania jako pakietu NPM `anime4k-webgpu`.
6. Implementacja możliwości zapisywania pojedynczej klatki wideo po przetworzeniu algorytmami Anime4K do pliku PNG za pomocą funkcji udostępnianej przez bibliotekę.
7. Implementacja mechanizmu dynamicznego włączania i wyłączania przetwarzania Anime4K podczas odtwarzania wideo, umożliwiającego przełączanie pomiędzy obrazem oryginalnym a przetworzonym bez ponownego uruchamiania renderowania.

### Etap 8. Analiza wydajności i jakości przetwarzania

1. Przygotowanie wizualnego porównania wyników redukcji szumu oraz wyostrzania obrazu.
2. Przygotowanie porównania algorytmów rekonstrukcji obrazu CNN i GAN.
3. Przygotowanie porównania algorytmów skalowania CNN x2 oraz GAN x3 i x4.
4. Przygotowanie porównania rezultatów algorytmów Anime4K z Real-ESRGAN.
5. Przeprowadzenie pomiarów czasu przetwarzania klatek na GPU dla różnych algorytmów.
6. Przeprowadzenie porównania wydajności przetwarzania na kartach NVIDIA RTX 3070 Ti i RTX 4090.
7. Przeprowadzenie pomiarów wydajności dla materiałów wideo o różnych rozdzielczościach.
8. Implementacja automatycznego obliczania metryk PSNR i SSIM dla obrazów przetworzonych przez wybrane algorytmy Anime4K w porównaniu z obrazami referencyjnymi.
9. Implementacja mechanizmu automatycznego eksportowania wyników testów wydajności algorytmów do pliku CSV, zawierającego nazwę algorytmu, rozdzielczość wejściową i wyjściową oraz średni czas przetwarzania klatki.

Plan powinien zawierać konkretne zadania, których realizację można zweryfikować poprzez analizę repozytorium GitHub, w tym kodu TypeScript, shaderów WebGPU, konfiguracji oraz udokumentowanych wyników eksperymentów.

Nie dodawaj funkcjonalności wykraczających poza opisany zakres projektu, takich jak własny odtwarzacz multimedialny, serwer do przetwarzania wideo, system kont użytkowników, trenowanie własnych modeli CNN lub GAN czy aplikacja mobilna.

Nie uwzględniaj również planowanych rozszerzeń opisanych w README w sekcji Future Improvements, takich jak równoległe wykonywanie niezależnych potoków czy wykorzystanie tekstur read-write w celu ograniczenia zużycia pamięci VRAM.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich realizacja zostanie następnie oceniona przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/xCyberpunkx/dental-backend](https://github.com/xCyberpunkx/dental-backend) - 058e7f5bd9301ef4b7e9900d2016ef6cb0ff5544 - dodatkowe zadania: zad 9 etap 3, zad 8 etap 4, zad 6 i 7 etap 5

interveiw:
Chcę zrealizować projekt: backend REST API systemu zarządzania gabinetem stomatologicznym.

Technologie: Node.js, Express, JavaScript, PostgreSQL, Prisma, Passport.js, JWT, Nodemailer, Google OAuth.

Wymagania projektu: Architektura routes/controllers/services/repositories, baza PostgreSQL i migracje Prisma, rejestracja i logowanie, tokeny JWT, autoryzacja, integracja Google OAuth, moduły administratorów, lekarzy i pacjentów, zarządzanie wizytami i typami wizyt, moduły płatności i akcji systemowych, obsługa e-mail, konfiguracja środowiska oraz wdrożenia.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Scrum, realizacja sprintami po 2 tyg. i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Konfiguracja backendu i architektury

1. Utworzenie projektu Node.js wraz z konfiguracją zależności w `package.json`.
2. Implementacja serwera HTTP Express w pliku `server.js`.
3. Przygotowanie konfiguracji zmiennych środowiskowych dla bazy danych, uwierzytelniania i usług zewnętrznych.
4. Przygotowanie struktury projektu z podziałem na katalogi `routes`, `controllers`, `services`, `repositories`, `middlewares`, `config` i `utils`.
5. Implementacja architektury przepływu danych: Routes → Controllers → Services → Repositories → Database.
6. Konfiguracja Nodemon umożliwiająca automatyczne ponowne uruchamianie serwera w środowisku developerskim.

### Etap 2. Baza danych i Prisma ORM

1. Konfiguracja połączenia aplikacji z bazą PostgreSQL.
2. Integracja Prisma ORM z projektem.
3. Przygotowanie schematu bazy danych w pliku `prisma/schema.prisma`.
4. Przygotowanie migracji bazy danych przy użyciu Prisma Migrate.
5. Implementacja skryptu `prisma/seed.js` umożliwiającego wypełnienie bazy danymi początkowymi.
6. Przygotowanie warstwy repozytoriów odpowiedzialnej za komunikację z bazą danych.

### Etap 3. Uwierzytelnianie i autoryzacja

1. Implementacja endpointu `POST /auth/register` umożliwiającego rejestrację użytkownika.
2. Implementacja endpointu `POST /auth/login` umożliwiającego logowanie użytkownika i otrzymywanie tokenu JWT.
3. Implementacja endpointu `POST /auth/logout` umożliwiającego wylogowanie użytkownika.
4. Implementacja mechanizmów generowania i weryfikacji tokenów uwierzytelniających w `utils/tokenUtil.js`.
5. Implementacja obsługi tokenów odświeżających na podstawie konfiguracji `REFRESH_TOKEN_SECRET`.
6. Przygotowanie middleware odpowiedzialnego za uwierzytelnianie i autoryzację dostępu do zasobów.
7. Konfiguracja Passport.js na potrzeby uwierzytelniania użytkowników.
8. Przygotowanie konfiguracji uwierzytelniania Google OAuth wraz z adresem callback.
9. Implementacja mechanizmu resetowania zapomnianego hasła użytkownika poprzez wygenerowanie jednorazowego tokenu, wysłanie odnośnika na adres e-mail oraz udostępnienie endpointu umożliwiającego ustawienie nowego hasła.

### Etap 4. Zarządzanie użytkownikami systemu

1. Implementacja modułu administratorów obejmującego routing, kontroler, serwis i repozytorium.
2. Implementacja endpointu `GET /admin` zwracającego listę administratorów.
3. Implementacja modułu lekarzy obejmującego routing, kontroler, serwis i repozytorium.
4. Implementacja endpointu `GET /doctors` zwracającego listę lekarzy.
5. Implementacja modułu pacjentów obejmującego routing, kontroler, serwis i repozytorium.
6. Implementacja endpointu `GET /patients` zwracającego listę pacjentów.
7. Implementacja kontroli dostępu do zasobów systemu z wykorzystaniem middleware autoryzacyjnego.
8. Implementacja endpointu `GET /doctors/:id` umożliwiającego pobranie szczegółowych informacji o wybranym lekarzu na podstawie jego identyfikatora, wraz z obsługą przypadku nieistniejącego użytkownika.

### Etap 5. Zarządzanie wizytami stomatologicznymi

1. Implementacja modułu wizyt obejmującego `appointmentRoutes.js`, `appointmentController.js`, `appointmentService.js` i `appointmentRepository.js`.
2. Implementacja endpointu `POST /appointments` umożliwiającego utworzenie wizyty.
3. Implementacja endpointu `GET /appointments` umożliwiającego pobranie listy wizyt.
4. Implementacja endpointu `DELETE /appointments/:id` umożliwiającego anulowanie wizyty.
5. Implementacja modułu typów wizyt, obejmującego odpowiedni routing, kontroler, serwis i repozytorium.
6. Implementacja endpointu `PUT /appointments/:id` umożliwiającego zmianę terminu istniejącej wizyty stomatologicznej, wraz z aktualizacją odpowiednich danych w bazie PostgreSQL.
7. Implementacja mechanizmu weryfikacji dostępności terminu przed utworzeniem lub zmianą wizyty, zapobiegającego rezerwowaniu dwóch wizyt u tego samego lekarza w nakładających się przedziałach czasowych.

### Etap 6. Dodatkowe moduły i komunikacja e-mail

1. Implementacja modułu płatności z podziałem na routing, kontroler, serwis i repozytorium.
2. Implementacja modułu akcji systemowych z podziałem na routing, kontroler, serwis i repozytorium.
3. Przygotowanie konfiguracji usługi wysyłania wiadomości e-mail przy użyciu Nodemailer.
4. Implementacja serwisu `mailService.js` odpowiedzialnego za obsługę wiadomości e-mail.
5. Integracja konfiguracji usługi e-mail z danymi uwierzytelniającymi przekazywanymi przez zmienne środowiskowe.

### Etap 7. Uruchamianie i konfiguracja wdrożeniowa

1. Przygotowanie pliku `.env.example` dokumentującego wymagane zmienne środowiskowe.
2. Przygotowanie polecenia uruchamiającego backend w trybie developerskim za pomocą `npm run dev`.
3. Przygotowanie konfiguracji wdrożeniowej aplikacji w pliku `vercel.json`.
4. Przygotowanie instrukcji instalacji zależności, migracji bazy danych i uruchamiania serwera.

Plan powinien zawierać konkretne zadania programistyczne, których realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza przedstawiony zakres, takich jak frontend aplikacji, generowanie dokumentacji medycznej, automatyczne rozpoznawanie chorób, integracja z systemami ubezpieczeń czy obsługa płatności przez konkretną zewnętrzną bramkę.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/Minor-Project-Study-Mate/StudyMate-App](https://github.com/Minor-Project-Study-Mate/StudyMate-App) - 3c557d250ae2e3a4104c2335941f6fc644882972, dodatkowe zadania 6 i 7 etap 2, zadanie 6 etap 3, zad 5 etap 5

interveiw:
Chcę zrealizować projekt: aplikację edukacyjną Flutter ułatwiającą studentom korzystanie z materiałów i usług uczelnianych.

Technologie: Flutter, Dart, Android.

Wymagania projektu: Ekran logowania i nawigacja, sekcje Resources, Courses, Classroom, Lectures, Favorites, Notice/Events i Profile Settings, dostęp do PDF, prezentacji i arkuszy egzaminacyjnych, katalog kursów i wykładów, wirtualna klasa, przesyłanie zadań, portal SAP, zapisywanie ulubionych materiałów, ogłoszenia, motyw jasny i ciemny oraz zbieranie opinii.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Konfiguracja aplikacji i nawigacja

1. Utworzenie projektu Flutter wraz z konfiguracją zależności w pliku `pubspec.yaml`.
2. Przygotowanie podstawowej struktury aplikacji i ekranu głównego.
3. Implementacja interfejsu logowania użytkownika.
4. Implementacja przechodzenia do ekranu głównego po pomyślnym zalogowaniu.
5. Implementacja nawigacji pomiędzy sekcjami Resources, Courses, Classroom, Lectures, Favorites, Notice/Events i Profile Settings.
6. Przygotowanie interfejsu dostosowującego układ elementów do różnych rozmiarów ekranów.

### Etap 2. Materiały edukacyjne

1. Implementacja sekcji Resources służącej do przeglądania materiałów dydaktycznych.
2. Implementacja przeglądania dokumentów PDF.
3. Implementacja dostępu do arkuszy egzaminacyjnych z poprzednich lat.
4. Implementacja dostępu do prezentacji PowerPoint.
5. Implementacja możliwości dodawania wybranych materiałów edukacyjnych do ulubionych.
6. Implementacja wyszukiwarki materiałów edukacyjnych umożliwiającej odnajdywanie dokumentów PDF, arkuszy egzaminacyjnych i prezentacji na podstawie ich nazw.
7. Implementacja możliwości pobierania wybranych materiałów edukacyjnych do pamięci urządzenia i ich przeglądania bez połączenia z Internetem.

### Etap 3. Kursy i wykłady

1. Implementacja sekcji Courses umożliwiającej przeglądanie dostępnych kursów.
2. Implementacja otwierania wybranego kursu za pomocą pojedynczego kliknięcia.
3. Implementacja sekcji Lectures umożliwiającej przeglądanie wykładów edukacyjnych z różnych dziedzin.
4. Dodanie możliwości wyboru wykładów pochodzących ze źródeł takich jak Gate Smashers, Algo Expert i Coding Wizard.
5. Implementacja otwierania wybranego wykładu w celu oglądania lub słuchania materiału.
6. Implementacja mechanizmu zapamiętywania postępu oglądania wykładów, umożliwiającego wznowienie odtwarzania materiału od ostatnio zapamiętanego momentu.

### Etap 4. Wirtualna klasa i integracja z portalem uczelnianym

1. Implementacja sekcji Classroom przeznaczonej do korzystania z wirtualnych zajęć.
2. Implementacja możliwości uczestniczenia w interaktywnych sesjach edukacyjnych.
3. Implementacja możliwości wykonywania aktywności w ramach wirtualnej klasy.
4. Implementacja możliwości przesyłania zadań w sekcji Classroom.
5. Implementacja możliwości śledzenia postępów edukacyjnych użytkownika.
6. Implementacja dostępu do portalu SAP z poziomu aplikacji.
7. Implementacja możliwości logowania do SAP Portal poprzez aplikację.

### Etap 5. Ulubione zasoby i aktualności

1. Implementacja sekcji Favorites przechowującej ulubione materiały, kursy i wykłady.
2. Implementacja oznaczania wybranych elementów jako ulubionych za pomocą ikony gwiazdki.
3. Implementacja wyświetlania zapisanych ulubionych elementów i zapewnienia szybkiego dostępu do nich.
4. Implementacja sekcji Notice/Events prezentującej ogłoszenia i aktualne wydarzenia uczelniane.
5. Implementacja filtrowania ogłoszeń i wydarzeń uczelnianych według kategorii oraz daty publikacji, umożliwiającego użytkownikowi wyświetlanie wybranych rodzajów aktualności.

### Etap 6. Profil użytkownika i ustawienia

1. Implementacja sekcji Profile Settings umożliwiającej dostęp do ustawień użytkownika.
2. Implementacja przełączania motywu aplikacji pomiędzy trybem jasnym a ciemnym.
3. Implementacja widoku umożliwiającego przeglądanie użytkowników aplikacji.
4. Implementacja funkcji przekazywania opinii i informacji zwrotnych o aplikacji.

Plan powinien zawierać konkretne zadania programistyczne, których realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza przedstawiony zakres, takich jak płatności, system ocen studentów, wideokonferencje stworzone od podstaw, własny system zarządzania uczelnią, chatbot AI czy generowanie materiałów edukacyjnych.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/gustavoxav/AgentChat](https://github.com/gustavoxav/AgentChat) - 961aed27e314a6fdfbeae9c901382dde0f659477

interveiw:
Chcę zrealizować projekt: frontend internetowy umożliwiający komunikację z agentami ContextNet za pomocą protokołu KQML.

Technologie: Next.js 15, React, TypeScript, Material-UI, Tailwind CSS, html5-qrcode, cookies-next.

Wymagania projektu: Responsywny czat, motywy jasny i ciemny, konfiguracja IP, portu i UUID, zapisywanie ustawień, skanowanie kodów QR, odczytywanie parametrów połączenia z URL, wysyłanie i odbieranie wiadomości, status agenta, obsługa tell/askOne/askAll/tellHow/achieve, predefiniowane akcje, powiadomienia i konfiguracja uruchamiania.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt:
Chcę stworzyć aplikację internetową **AgentChat (ContextNet App)**, której celem będzie umożliwienie użytkownikom komunikacji z inteligentnymi agentami działającymi w sieci ContextNet.

System powinien udostępniać responsywny interfejs konwersacyjny, umożliwiać konfigurację połączenia z agentami oraz wysyłanie poleceń z wykorzystaniem protokołu KQML (Knowledge Query and Manipulation Language).

Aplikacja powinna również umożliwiać monitorowanie danych i statusu połączonego agenta oraz ułatwiać sterowanie urządzeniami IoT poprzez wykonywanie predefiniowanych akcji.

**Technologie:** Next.js 15, React, TypeScript, Material-UI (MUI), Tailwind CSS, html5-qrcode, cookies-next, Node.js.

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Konfiguracja projektu i interfejsu użytkownika

1. Utworzenie projektu Next.js 15 z wykorzystaniem App Router i TypeScript.
2. Przygotowanie konfiguracji projektu, zależności oraz skryptów uruchomieniowych w `package.json`.
3. Integracja biblioteki Material-UI w celu budowania komponentów interfejsu.
4. Konfiguracja Tailwind CSS oraz przygotowanie globalnych stylów aplikacji.
5. Implementacja responsywnego interfejsu dostosowanego do komputerów, tabletów i telefonów.
6. Implementacja trybu jasnego i ciemnego z możliwością ręcznego przełączania.
7. Implementacja automatycznego wykrywania preferencji motywu systemowego.

### Etap 2. Konfiguracja połączenia z siecią ContextNet

1. Implementacja ekranu początkowego umożliwiającego wprowadzenie danych połączenia.
2. Implementacja formularza konfiguracji zawierającego adres IP serwera ContextNet, port, identyfikator UUID agenta i UUID użytkownika.
3. Implementacja automatycznego generowania UUID użytkownika.
4. Implementacja obsługi domyślnego portu komunikacyjnego 5500.
5. Przygotowanie kontekstu React służącego do przechowywania danych połączenia.
6. Implementacja lokalnego zapisywania ustawień połączenia w celu ich ponownego wykorzystania.
7. Implementacja przechodzenia z ekranu konfiguracji do interfejsu rozmowy po wprowadzeniu danych.

### Etap 3. Konfiguracja przez kod QR i adres URL

1. Integracja biblioteki `html5-qrcode` umożliwiającej odczytywanie kodów QR za pomocą kamery urządzenia mobilnego.
2. Implementacja interfejsu skanowania kodu QR.
3. Implementacja odczytywania z kodu QR danych `ip`, `port`, `agentUUID` i `userUUID`.
4. Implementacja automatycznego uzupełniania formularza konfiguracji na podstawie zeskanowanego kodu QR.
5. Implementacja odczytywania parametrów połączenia z adresu URL.
6. Implementacja obsługi wartości `userUUID=auto`, powodującej automatyczne wygenerowanie identyfikatora użytkownika.
7. Implementacja obsługi opcjonalnych parametrów URL `strength` i `message`, pozwalających na automatyczne wysłanie polecenia KQML.

### Etap 4. Interfejs komunikacji z agentami

1. Implementacja widoku czatu umożliwiającego komunikację z wybranym agentem.
2. Implementacja komponentu wprowadzania wiadomości i poleceń przez użytkownika.
3. Implementacja komponentu wyświetlającego wiadomości w postaci dymków konwersacyjnych.
4. Implementacja wysyłania poleceń do agenta za pośrednictwem sieci ContextNet.
5. Implementacja odbierania i prezentowania odpowiedzi agenta w interfejsie czatu.
6. Implementacja komunikacji z agentem w czasie rzeczywistym.
7. Implementacja komponentu wyświetlającego dane i status połączonego agenta.

### Etap 5. Obsługa protokołu KQML

1. Implementacja obsługi polecenia `tell`, umożliwiającego przekazywanie informacji agentowi.
2. Implementacja obsługi polecenia `askOne`, umożliwiającego pobieranie ostatniego rekordu danego wyrażenia.
3. Implementacja obsługi polecenia `askAll`, umożliwiającego pobieranie wszystkich rekordów odpowiadających danemu wyrażeniu.
4. Implementacja obsługi polecenia `tellHow`, umożliwiającego przekazywanie agentowi definicji wyrażenia.
5. Implementacja obsługi polecenia `achieve`, umożliwiającego zlecanie agentowi wykonania działania.
6. Implementacja mechanizmu wyboru rodzaju polecenia KQML z poziomu interfejsu użytkownika.
7. Implementacja listy predefiniowanych akcji KQML umożliwiających szybkie wysyłanie popularnych poleceń.

### Etap 6. Komponenty pomocnicze i zarządzanie interfejsem

1. Implementacja komponentu prezentującego powiadomienia użytkownikowi.
2. Implementacja mechanizmu zarządzania komunikatami i powiadomieniami za pomocą komponentu Snackbar.
3. Implementacja mechanizmu wykrywania urządzeń mobilnych w celu dostosowania interfejsu.
4. Implementacja mechanizmu obsługi hydracji komponentów React.
5. Implementacja komponentu stopki aplikacji.
6. Przygotowanie mechanizmu zarządzania plikami cookies z wykorzystaniem biblioteki `cookies-next`.

### Etap 7. Uruchamianie i przygotowanie aplikacji

1. Przygotowanie konfiguracji umożliwiającej uruchomienie aplikacji w trybie developerskim poleceniem `npm run dev`.
2. Przygotowanie konfiguracji budowania wersji produkcyjnej poleceniem `npm run build`.
3. Przygotowanie możliwości uruchomienia wersji produkcyjnej za pomocą `npm start`.
4. Przygotowanie konfiguracji projektu umożliwiającej wdrożenie aplikacji internetowej.

Każde zadanie powinno dotyczyć konkretnej funkcjonalności lub komponentu, którego realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności nieuwzględnionych w wymaganiach, takich jak logowanie za pomocą kont zewnętrznych, trenowanie modeli AI, własny backend agentowy, tworzenie agentów za pomocą interfejsu, system płatności czy aplikacja mobilna natywna.

Nie uwzględniaj również funkcjonalności wymienionych w README jako planowane na wersję 1.1:

- Zapisywanie historii konwersacji.
- Powiadomienia push.
- Jednoczesna obsługa wielu agentów.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/3RFUNn/Multi-Agent-Town-Story-Simulator](https://github.com/3RFUNn/Multi-Agent-Town-Story-Simulator) - d1fee946b49b5c106ee804acf557a779d6cb0b26

interveiw:
Chcę zrealizować projekt: symulator wirtualnego miasteczka, w którym autonomiczni agenci wykonują działania i tworzą historie za pomocą LLM.

Technologie: Python, Flask, Flask-SocketIO, JavaScript, OpenAI API, py_trees, pandas, scikit-learn, TextBlob, NetworkX.

Wymagania projektu: Model agentów, osobowości, potrzeby i harmonogramy, mapa miasteczka, przemieszczanie i BFS, drzewa zachowań, interakcje, pamięć wydarzeń, kolejne kroki symulacji, generowanie dzienników i historii przez LLM, interfejs WWW aktualizowany przez [Socket.IO](http://socket.io/), kontrola symulacji, analiza narracji, sentymentu, rutyn i relacji społecznych oraz eksport wyników.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Kanban, realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner:
prompt
Chcę stworzyć projekt **Multi-Agent Town Story Simulator**, którego celem będzie symulowanie życia wirtualnego miasteczka zamieszkanego przez autonomicznych agentów oraz automatyczne generowanie historii na podstawie ich zachowań.

Każdy agent powinien posiadać własną osobowość, potrzeby, harmonogram dnia, relacje społeczne i pamięć zdarzeń. Agenci powinni podejmować decyzje na podstawie drzew zachowań (Behavior Trees), niezależnie od modelu językowego.

Model LLM powinien analizować dzienniki zdarzeń z symulacji i generować indywidualne pamiętniki agentów oraz wspólną historię całego miasteczka.

System powinien udostępniać internetowy interfejs wizualizujący przebieg symulacji w czasie rzeczywistym oraz moduł analizy wygenerowanych narracji.

**Technologie:** Python, Flask, Flask-SocketIO, JavaScript, HTML, CSS, [Socket.IO](http://socket.io/), OpenAI API, py_trees, pandas, NumPy, scikit-learn, TextBlob, NetworkX, Matplotlib, seaborn, python-dotenv.

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie projektu i środowiska

1. Przygotowanie struktury projektu Python z podziałem na moduły `behavior`, `simulation` i `static`.
2. Implementacja serwera Flask w pliku `app.py`.
3. Integracja Flask-SocketIO umożliwiająca komunikację między backendem i frontendem w czasie rzeczywistym.
4. Przygotowanie skryptu `command.py` do uruchamiania symulacji i obsługi komunikacji z interfejsem.
5. Implementacja odczytywania klucza OpenAI API ze zmiennych środowiskowych za pomocą `python-dotenv`.

### Etap 2. Modelowanie agentów i miasteczka

1. Implementacja modelu agenta w `simulation/entities.py`, zawierającego jego tożsamość, bieżącą lokalizację oraz stan.
2. Przygotowanie konfiguracji agentów w `simulation/config.py`, obejmującej osobowości, potrzeby, harmonogramy i relacje społeczne.
3. Implementacja reprezentacji miasteczka i jego lokalizacji na podstawie danych mapy.
4. Implementacja mechanizmu przechowywania i aktualizowania potrzeb agentów.
5. Implementacja mechanizmu przemieszczania się agentów pomiędzy lokalizacjami miasteczka.
6. Implementacja wyszukiwania ścieżki pomiędzy lokalizacjami za pomocą algorytmu BFS (`find_path_bfs`).

### Etap 3. Implementacja drzew zachowań

1. Przygotowanie struktury drzew zachowań w modułach `behavior/behavior_tree.py` i `behavior/agent_behaviors.py`.
2. Implementacja węzłów zachowań opartych na bibliotece `py_trees`.
3. Implementacja zachowania `FollowPath` odpowiadającego za podążanie agenta wyznaczoną trasą.
4. Implementacja zachowania `ExploreAction` umożliwiającego eksplorowanie otoczenia.
5. Implementacja zachowania `PickUpItem` umożliwiającego podnoszenie przedmiotów przez agenta.
6. Implementacja obsługi węzła `QueryRAG` wykorzystywanego podczas podejmowania decyzji.
7. Implementacja mechanizmu `StatefulSelector`, wybierającego wykonywaną sekwencję zachowań na podstawie heurystyki i stanu agenta.
8. Implementacja priorytetyzacji sekwencji zachowań związanych z podnoszeniem i dostarczaniem przedmiotów.
9. Zapewnienie niezależności mechanizmu podejmowania decyzji przez agentów od generowania tekstu przez model LLM.

### Etap 4. Silnik symulacji i pamięć agentów

1. Implementacja klasy `Manager` w `simulation/manager.py`, zarządzającej przebiegiem symulacji.
2. Implementacja wykonywania kolejnych kroków czasowych symulacji (*ticks*).
3. Implementacja aktualizacji stanu i wykonywania drzewa zachowań każdego aktywnego agenta podczas kolejnych kroków.
4. Implementacja mechanizmu interakcji agentów ze środowiskiem i innymi agentami.
5. Implementacja struktury `AgentMemoryStream`, przechowującej obserwacje, działania i zmiany stanu agenta.
6. Implementacja rejestrowania przebiegu symulacji na potrzeby późniejszego generowania narracji.

### Etap 5. Generowanie dzienników i historii przez LLM

1. Implementacja modułu `LLMHandler` w `simulation/llm_handler.py`, odpowiedzialnego za komunikację z OpenAI API.
2. Przygotowanie mechanizmu generowania promptów na podstawie osobowości agentów oraz zapisanych zdarzeń.
3. Implementacja klasy `NarrativeSystem` w `simulation/narrative/narrative_system.py`.
4. Implementacja generowania indywidualnych dzienników agentów w pierwszej osobie po zakończeniu dnia symulacji.
5. Implementacja generowania wspólnej historii miasteczka w trzeciej osobie na podstawie dzienników poszczególnych agentów.
6. Implementacja zapisywania wygenerowanych dzienników i historii w katalogu `simulation/narrative/daily_stories/`.
7. Zapewnienie, że wygenerowane teksty nie zmieniają rzeczywistego stanu agentów ani przebiegu symulacji.

### Etap 6. Interfejs internetowy

1. Przygotowanie interfejsu WWW za pomocą plików `static/index.html`, `static/style.css` i `static/script.js`.
2. Implementacja wizualizacji mapy miasteczka oraz rozmieszczenia agentów.
3. Implementacja aktualizowania położenia i działań agentów w czasie rzeczywistym z wykorzystaniem [Socket.IO](http://socket.io/).
4. Implementacja panelu listy agentów z możliwością wyboru konkretnego agenta.
5. Implementacja wyświetlania szczegółowych informacji o agencie i jego aktualnych potrzebach.
6. Implementacja panelu prezentującego dzienną historię miasteczka.
7. Implementacja panelu dziennika zdarzeń symulacji.
8. Implementacja możliwości przeglądania informacji o lokalizacjach miasteczka.
9. Implementacja przycisków wstrzymywania i wznawiania symulacji.

### Etap 7. Analiza wygenerowanych narracji

1. Implementacja skryptu `narrative_analyzer.py` przetwarzającego zapisane dzienniki i historie z kolejnych dni.
2. Implementacja analizy podobieństwa dzienników agentów do wspólnej historii z wykorzystaniem TF-IDF i podobieństwa cosinusowego.
3. Implementacja analizy spójności zachowań agentów w te same dni tygodnia.
4. Implementacja analizy sentymentu wypowiedzi agentów za pomocą TextBlob.
5. Implementacja wykrywania wzorców zachowań i zmian codziennych rutyn agentów na podstawie słów kluczowych.
6. Implementacja analizy częstotliwości interakcji pomiędzy agentami.
7. Implementacja tworzenia grafu relacji społecznych za pomocą NetworkX.
8. Implementacja generowania diagramu architektury systemu.
9. Implementacja generowania wykresów i map cieplnych przedstawiających wyniki analiz.
10. Implementacja eksportowania wyników analiz do plików CSV, PNG oraz raportu tekstowego w katalogu `results/`.

### Etap 8. Konfiguracja i uruchamianie systemu

1. Implementacja możliwości dodawania i konfigurowania nowych agentów w `simulation/config.py`.
2. Przygotowanie mechanizmu modyfikowania zachowań agentów przez edycję drzew zachowań.
3. Przygotowanie możliwości zmieniania układu miasteczka za pomocą `static/map_data.json`.
4. Przygotowanie możliwości modyfikowania promptów generujących dzienniki i historie.
5. Przygotowanie możliwości uruchomienia serwera poleceniem `python app.py`.
6. Przygotowanie możliwości uruchomienia symulacji poleceniem `python command.py`.
7. Przygotowanie możliwości uruchomienia analizy narracji poleceniem `python narrative_analyzer.py`.

Plan powinien zawierać konkretne zadania programistyczne, których realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności wykraczających poza przedstawiony zakres projektu, takich jak multiplayer, logowanie użytkowników, system płatności, sterowanie agentami bezpośrednio przez LLM, trenowanie własnego modelu językowego czy generowanie grafiki za pomocą AI.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

1. [https://github.com/Hunterdii/Smart-AI-Resume-Analyzer](https://github.com/Hunterdii/Smart-AI-Resume-Analyzer) - 2805da0f8e70dfadf1b9992d7201515a87c82301

interview agent:
Chcę zrealizować projekt: aplikację internetową analizującą i tworzącą CV oraz wspierającą użytkownika w przygotowaniu dokumentów rekrutacyjnych.

Technologie: Python, Streamlit, SQLite3, spaCy, NLTK, PyPDF2, python-docx, scikit-learn, Plotly, Google Gemini API.

Wymagania projektu: Wczytywanie PDF i DOCX, ekstrakcja tekstu, analiza ATS, słowa kluczowe i umiejętności, rekomendacje poprawy CV, integracja z Gemini, analiza względem ogłoszenia, raport PDF, kreator CV z czterema szablonami, eksport CV, wyszukiwanie ofert LinkedIn, rekomendacje kursów, dashboard, formularz opinii, panel administracyjny i konfiguracja wdrożeniowa.

Region wdrożenia: lokalnie, bez ograniczeń geograficznych.
Termin zakończenia: 31 marca 2027 r.
Preferowany sposób pracy: Scrum, realizacja sprintami po 1 tyg., realizacja etapami i podział na konkretne zadania.

To są wszystkie informacje dotyczące mojego projektu. Proszę je zapisać w stanie wywiadu.

planner agent:
Chcę stworzyć aplikację internetową **Smart AI Resume Analyzer**, której celem będzie wspomaganie użytkowników w analizowaniu, tworzeniu i optymalizowaniu CV pod kątem wymagań rekrutacyjnych.

System powinien umożliwiać przesyłanie istniejących dokumentów CV, analizowanie ich zgodności z systemami ATS, identyfikowanie brakujących słów kluczowych i umiejętności oraz generowanie rekomendacji dotyczących poprawy dokumentu.

Aplikacja powinna również oferować kreator CV z gotowymi szablonami, analizę CV za pomocą Google Gemini, wyszukiwanie ofert pracy, dashboard oraz formularz opinii użytkowników.

**Technologie:** Python, Streamlit, HTML, CSS, JavaScript, SQLite3, spaCy, NLTK, PyPDF2, python-docx, scikit-learn, Plotly, openpyxl, Google Gemini API.

Podziel realizację projektu na następujące etapy i zadania:

### Etap 1. Przygotowanie aplikacji i środowiska

1. Utworzenie projektu Python z głównym plikiem `app.py` i konfiguracją zależności w `requirements.txt`.
2. Implementacja aplikacji internetowej za pomocą frameworka Streamlit.
3. Przygotowanie interfejsu użytkownika z wykorzystaniem własnych stylów CSS oraz komponentów HTML.
4. Implementacja nawigacji pomiędzy modułami Resume Analyzer, Resume Builder, Dashboard, Job Search, Feedback i About.
5. Konfiguracja bazy SQLite3 do przechowywania danych wykorzystywanych przez aplikację.
6. Przygotowanie obsługi zmiennych środowiskowych oraz klucza Google Gemini API.

### Etap 2. Wczytywanie i przetwarzanie dokumentów CV

1. Implementacja interfejsu umożliwiającego przesyłanie dokumentów CV.
2. Implementacja odczytywania i ekstrakcji tekstu z plików PDF za pomocą PyPDF2.
3. Implementacja odczytywania dokumentów Word za pomocą python-docx.
4. Implementacja wstępnego przetwarzania tekstu CV z wykorzystaniem technik NLP.
5. Integracja bibliotek spaCy i NLTK do analizy treści dokumentów.

### Etap 3. Analiza CV i zgodności z wymaganiami ATS

1. Implementacja mechanizmu obliczania wyniku zgodności CV z systemami ATS.
2. Implementacja wykrywania słów kluczowych występujących w CV.
3. Implementacja identyfikowania brakujących słów kluczowych istotnych dla wybranego stanowiska.
4. Implementacja analizy umiejętności kandydata i wykrywania brakujących kompetencji.
5. Implementacja generowania rekomendacji dopasowanych do wybranej roli zawodowej.
6. Implementacja prezentowania punktacji CV oraz wyników analizy w interfejsie użytkownika.
7. Implementacja wizualizacji wyników analizy, w tym brakujących umiejętności i słów kluczowych, za pomocą wykresów Plotly.

### Etap 4. Analiza i optymalizacja CV za pomocą AI

1. Integracja aplikacji z Google Gemini API.
2. Implementacja analizy CV z wykorzystaniem modelu AI.
3. Implementacja możliwości analizowania CV względem własnego opisu stanowiska wprowadzonego przez użytkownika.
4. Implementacja generowania rekomendacji dotyczących poprawy zawartości CV.
5. Implementacja generowania rekomendacji dotyczących formatowania i słów kluczowych.
6. Implementacja prezentowania oceny AI oraz statystyk dokumentu.
7. Implementacja generowania raportu PDF zawierającego wyniki analizy CV przez AI.

### Etap 5. Kreator CV

1. Implementacja interfejsu kreatora CV pozwalającego na przygotowanie dokumentu od podstaw.
2. Implementacja formularzy umożliwiających wprowadzanie danych osobowych i kontaktowych.
3. Implementacja edycji sekcji CV, takich jak umiejętności, osiągnięcia i zainteresowania.
4. Implementacja czterech szablonów CV: Modern, Minimal, Professional i Creative.
5. Implementacja możliwości wyboru szablonu i dostosowania zawartości dokumentu.
6. Implementacja eksportowania wygenerowanego CV do formatu PDF.

### Etap 6. Wyszukiwanie ofert pracy i rekomendacje zawodowe

1. Implementacja modułu Job Search umożliwiającego wyszukiwanie ofert pracy.
2. Implementacja prezentowania informacji o rynku pracy i wyróżnionych firmach.
3. Implementacja mechanizmu pobierania ofert pracy z LinkedIn.
4. Implementacja interfejsu prezentującego wyniki wyszukiwania ofert z LinkedIn.
5. Implementacja prezentowania rekomendacji kursów i materiałów wideo związanych z rozwojem zawodowym użytkownika.

### Etap 7. Dashboard, opinie i administracja

1. Implementacja modułu Dashboard do prezentowania informacji i statystyk aplikacji.
2. Implementacja interaktywnych wykresów i zestawień danych.
3. Implementacja formularza umożliwiającego użytkownikom przekazywanie opinii o aplikacji.
4. Implementacja panelu administratora.
5. Implementacja logowania umożliwiającego uzyskanie dostępu do panelu administratora.
6. Implementacja modułu About prezentującego informacje o aplikacji.

### Etap 8. Uruchomienie i wdrożenie

1. Przygotowanie możliwości lokalnego uruchomienia aplikacji poleceniem `streamlit run app.py`.
2. Przygotowanie konfiguracji kontenerowej aplikacji z wykorzystaniem Dockerfile.
3. Przygotowanie konfiguracji i instrukcji wdrożenia aplikacji w środowisku Streamlit Cloud.

Każde zadanie powinno dotyczyć konkretnej funkcjonalności, komponentu lub mechanizmu, którego realizację można zweryfikować poprzez analizę plików źródłowych repozytorium GitHub.

Nie dodawaj funkcjonalności niewymienionych w wymaganiach, takich jak automatyczne wysyłanie aplikacji o pracę, prowadzenie rozmów rekrutacyjnych, własny model językowy, system płatności czy automatyczne publikowanie CV w serwisach rekrutacyjnych.

Wszystkim zadaniom nadaj początkowy status `not_started`, ponieważ ich wykonanie zostanie następnie ocenione przez agenta monitorującego postęp prac na podstawie repozytorium GitHub.

---

PROMPTY DLA TRACKING AGENTA:
1.
Przeanalizuj aktualny stan mojego repozytorium GitHub i porównaj go z przygotowanym planem projektu.

Sprawdź, które zadania zostały zrealizowane, i zaktualizuj ich statusy zgodnie z rzeczywistym postępem prac.
2.
Przeprowadź dodatkową weryfikację zadań, które nie mają statusu `done`.

Sprawdź, czy w historii commitów, diffach oraz odpowiednich plikach źródłowych znajdują się dodatkowe informacje uzasadniające zmianę ich statusów.

Zaktualizuj statusy wyłącznie wtedy, gdy znajdziesz odpowiednie dowody. Jeśli dotychczasowe statusy są uzasadnione, pozostaw je bez zmian.
3.
Przeprowadź szczegółową, ponowną analizę wszystkich zadań, które nadal nie mają statusu `done`.

Dla każdego zadania sprawdź powiązane pliki źródłowe, istotne diffy commitów oraz implementację funkcjonalności w różnych modułach projektu.

Nie ograniczaj analizy do nazw plików ani opisów commitów. Zweryfikuj, czy dostępny kod rzeczywiście odpowiada wymaganiom danego zadania.

Jeżeli znajdziesz dowody pełnej realizacji, ustaw `done`. Jeżeli znajdziesz dowody częściowej realizacji, ustaw `in_progress`. Jeżeli dowody są niewystarczające, pozostaw `not_started`.

Nie zmieniaj statusów wyłącznie z powodu ponowienia prośby. Dopuszczalnym wynikiem analizy jest brak jakichkolwiek zmian.

---

Przeprowadzone rozmowy:

FloodMonitor_Offline: