# Analiza rynku pracy i wynagrodzeń w ochronie zdrowia (GUS)

## Opis projektu
Interaktywny dashboard **People Analytics** w **Power BI**, analizujący wynagrodzenia, koncentrację wakatów oraz dynamikę ruchu kadr w polskiej ochronie zdrowia i pomocy społecznej (sekcja PKD Q) w latach **2018-2024**. Projekt opiera się na oczyszczeniu i transformacji publicznych danych statystycznych w **Power Query** oraz modelowaniu w schemacie gwiazdy w **Power BI**, wspierając dyrektorów placówek medycznych i zespoły HR w planowaniu budżetów płacowych oraz rekrutacji.

**Pytanie biznesowe:** Jak kształtują się wynagrodzenia, koncentracja wakatów oraz bilans tworzenia i likwidacji miejsc pracy w polskiej ochronie zdrowia w latach 2018–2024 w podziale na województwa — i jak rynkowe wskaźniki przekładają się na skalę pojedynczej placówki?

**Główny wynik (2024):** Średnie wynagrodzenie w sektorze osiągnęło **8,63 tys. zł (+14,5% r/r)** przy dodatnim bilansie miejsc pracy (**+206,4**; wskaźnik tworzenia **1,8**), jednak **48,8%** wszystkich wakatów skupiło się w zaledwie **3 województwach** (z liderem wakatów Mazowieckim: **28,4**).

Dashboard składa się z trzech głównych widoków analitycznych:

* **01 Rynek pracy:** Ogólna kondycja sektora, średnia płaca (`8,63 tys. zł`), dynamika płac r/r (`14,5%`), relacja płac do gospodarki (`11,8%`), poziom krajowy wakatów (`107,0`), wielkość zatrudnienia (`744 tys.`) oraz trendy płacowo-zatrudnieniowe w latach 2018–2024 i zestawienie województw odstających pod względem wakatów.
* **02 Analiza regionalna:** Zróżnicowanie między województwami, lider płacowy (`Podlaskie: 9,04 tys. zł`), rozpiętość płac Max–Min (`989,30 zł`), udział TOP 3 w wakatach (`48,8%`), korelacja między płacami, wakatami i zatrudnieniem (wykres punktowy) oraz tabela rankingowa z relacją płac do lokalnej gospodarki.
* **03 Dynamika ruchu kadr:** Przepływy etatów (`465,3` nowych vs. `258,9` zlikwidowanych miejsc pracy, bilans `+206,4`, wskaźnik tworzenia `1,8`), dynamiczne przełączanie wskaźników regionalnych (Field Parameters) oraz interaktywny **Symulator skali placówki (benchmark HR)** przeliczający rynkowe wskaźniki na wielkość konkretnej organizacji.

## Kluczowe wnioski biznesowe

* **Wysokie płace nie eliminują niedoborów kadrowych:** Mimo że Mazowieckie zajmuje drugie miejsce pod względem średniej płacy (`9 019,64 zł`), generuje zdecydowanie najwięcej wakatów w kraju (`28,40` przy zatrudnieniu `117,2 tys.` osób). W dużych ośrodkach popyt na kadry przewyższa zdolność samego wynagrodzenia do przyciągania pracowników.
* **Silna koncentracja popytu w trzech regionach:** Blisko połowa (**48,8%**) wszystkich wolnych miejsc pracy w sektorze (`107,20` w skali kraju) skupia się w TOP 3 województwach: Mazowieckim (`28,40`), Wielkopolskim (`12,00`) oraz Śląskim (`11,90`), co wymusza bardziej agresywne strategie rekrutacyjne w głównych aglomeracjach niż w mniejszych ośrodkach.
* **Wyższa atrakcyjność relatywna poza największymi aglomeracjami:** W regionach o niższej ogólnej średniej płacowej ochrona zdrowia buduje silną przewagę konkurencyjną względem lokalnego rynku pracy — m.in. w Świętokrzyskim (`+22,9%`), Podlaskim (`+21,5%`) i Lubelskim (`+20,2%`), podczas gdy w Mazowieckim przewaga ta wynosi `+4,9%`.
* **Stabilny bilans netto i wartość benchmarku placówki:** W całym okresie 2018–2024 liczba nowych miejsc pracy przewyższała liczbę miejsc zlikwidowanych (`1,8` wskaźnika tworzenia w 2024 r.). Symulator skali placówki pozwala odnieść dane makro do własnej organizacji (np. dla placówki liczącej `750` pracowników rynkowy benchmark na 2024 r. wynosi `469,0` nowych etatów, `108,0` wakatów oraz `208,0` bilansu etatów).

## Technologie i umiejętności

* **Power Query (ETL):** Czyszczenie danych źródłowych GUS, ujednolicanie jednostek, standaryzacja nazw województw i przygotowanie tabel do modelu analitycznego.
* **Power BI (Modelowanie i wizualizacja):** Model danych w schemacie gwiazdy, spójny układ 3 stron z nawigacją przyciskową, formatowanie warunkowe oraz parametry pól (Field Parameters).
* **Miary DAX:** Obliczenia dynamiki r/r, relacji płac do gospodarki, udziału TOP 3 w wakatach, wskaźnika tworzenia miejsc pracy oraz logika symulatora What-If z normalizacją skali (`* 1000`).

## Załączone pliki

* **Zrzuty ekranu (Screenshots):**
  * Widok `01 Rynek pracy`
  * Widok `02 Analiza regionalna`
  * Widok `03 Dynamika ruchu kadr`
* **`Ochrona_zdrowia_GUS.pbix`:** Plik źródłowy dashboardu Power BI
## Źródło danych i przepływ (Schemat)

* **Źródło:** Główny Urząd Statystyczny (GUS) — publiczne zestawy danych dla sekcji *Opieka zdrowotna i pomoc społeczna* (PKD Q) za lata **2018-2024**, obejmujące poziom i dynamikę wynagrodzeń (w sektorze oraz w gospodarce ogółem), wielkość zatrudnienia, wolne miejsca pracy oraz nowe i zlikwidowane miejsca pracy w podziale na 16 województw.
* **Przepływ danych:** Dane źródłowe GUS → czyszczenie i standaryzacja w **Power Query** → model gwiazdy w **Power BI** (`dim_wojewodztwa`, `dim_lata`, `fact_ruch_zatrudnionych`) → dynamiczne miary **DAX** i symulator What-If zasilające 3 widoki raportu.
