# 1. Wstęp 
Głównym celem działań testowych jest dostarczenie interesariuszom informacji o jakości testowanego produktu. 
W przygotowanym dokumencie zostały zebrane kluczowe informacje na temat działań testowych. Zostały wyszczególnione wszystie komponenty oprogramowania, które zostaną poddane weryfikacji, typy testów jakie zostaną przeprowadzone. 
 
# 2. Zakres testów
•	Realizowane typy testów: 
•	Jednostkowe
•	Funkcjonalne 
•	Wydajnościowe
 
•	Typy testów, które nie będą przeprowadzone:
•	Testy automatyczne (niewysatrczający budżet, na etap związany z testowaniem)
 
# 3.Przedmioty testów
Komponentem poddawanym testom jest wyszukiwarka ze strony głównej Airbnb.pl z uwzględnieniem całej logiki filtrowania po odpowiednich polach. 
 
# 4. Kryteria zaliczenia/ niezaliczenia testów
•	Wykonanie zaprojektowanych przypadków testowych 
•	Czas odpowiedzi serwera nie przekracza 1s
 
# 5. Kryteria wejśnia/wyjścia
1.	Kryteria wejścia 
•	Zakończona jest faza implementacji wyszukiwarki 
•	Działające i skonfigurowane środowisko testowe 
•	Dostęp do wirtualnej, działającej i skonfigurowanej maszyny wirtualnej
2. Kryteria wyjścia 
•	Wszystkie przypadki testowe zostały zakończone pomyślnie 
•	Komponent spełnia wsyzstkie ustalone założenia z załączonej dokumentacji 
 
# 6. Lista wymagań funkcjonalności do przetestowania 
Załączenie wsyztskich dokumentacji, user story, scenariuszy itp.
 
# 7.Środowisko testowe
•	Testowy serwer
•	System Windows 10 Home 64 bit
•	Przeglądarki biorące udział w testach: Firefox, Edge, Opera, Safari
 
# 8. Harmonogram testów
1.	Przeprowadzenie testów funkcjonalnych
•	weryfikacja funkcjonalności w oparciu o user story - 3,5h
•	wykonanie wcześniej zaporjektowanych przypadków testowych - 1h
•	werfikacja warstwy backendowej 
2. Przeprowadzenie testów wydajnościowych
•	Weryfikacja czasu odpowiedzi 
•	Weryfikacja jaka jest maksymalna ilość requestów przy jakiej wyszukiwarka działa stabilnie 

# 9. Raport z testów
•	Lista zrealizowanych przypadków testowych wraz ze statusami 
•	Pomiary z testów wydajnościowych 
•	Raporty z testów
 
# 10. Narzędzia wykorzystywane w testach
•	Jmeter
•	TestLink
•	Jira
•	Browserstack
 
# 11.Zarządznie incydentami/błędami
W procesie testowym każdy wykryty błąd powinien być odpowiednio zaraportowany do systemu Jira.
Uwzględniając przy tym priorytet błędu, osobę przypisaną (developer), komponent którego dotyczy problem.
Zgodnie z przyjętym flow przez naszą organizację taki problem powinien zostać naprawiony przez developera i trafić do retestów.
 
# 12. Role i odpowiedzialność
Eliza Kwiatkowska - implementacja skryptów testów automatycznych 
Mariusz Tarczyński - wykonywanie przypadków testowych 
XYZ - projektowanie przypadków testowych


