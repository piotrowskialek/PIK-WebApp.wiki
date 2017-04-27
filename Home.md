Aplikacja do śledzenia notowań spółek giełdowych i możliwości wprowadzania swoich strategii inwestycyjnych. Nacisk w ilości funkcjonalności kładziemy przede wszystkim na interfejs. 

Aplikacja będzie miała jedną stronę (single page application), wszystkie elementy będą asynchronicznie pobierane interfejsem AJAX. Będzie możliwość wyboru spółki, dla której wyświetla się wykres notowań z wybranego okresu oraz predykowany wykres w przyszłości. Predykcję planujemy obsłużyć na kilka sposobów, np. uznając że do zadanego okresu w przyszłości, cena za akcję będzie stała (bardzo bardzo naiwne), aproksymacja liniowa (bardzo naiwne) lub aproksymacja inną funkcją, zapewne wielomianem (troszkę mniej naiwne niż bardzo naiwne). 

Dane pozyskujemy ze strony: https://openexchangerates.org/ która udostępnia restowe api. Możemy stamtąd zebrać dane o amerykańskich spółkach; dane są odświeżane raz na godzinę, dostajemy od razu json ze wszystkimi spółkami, kursami ich akcji oraz timestampem. Te dane będziemy zbierać dedykowaną klasą kliencką do tego serisu - 'zbieracz' - co godzinę i będziemy je trzymać w swojej bazie. Możemy odpytać serwer za darmo maksymalnie 1000 razy w ciągu miesiąca, co przy założeniu, że odpytujemy co godzinę, daje nam wynik 24*31=741 zapytań na miesiąć. Zdajemy sobie sprawę z braku komercyjnej użyteczności takich danych, ale wszystkie serwisy udostępniające bardziej aktualne dane wymagają (często grubych) opłat oraz to nie jest projekt komercyjny :).

Początkowo zakładaliśmy zastosowanie noSQL-owej bazy Cassandra, jednak do tego typu danych od razu narzuca się schemat relacyjny, z tabelami 'Spółki' i 'Notowania' i relacją 1-N między nimi. Zaimplementujemy to więc na bazie relacyjnej, PostgreSQL. Komunikacja pomiędzy aplikacją pozostaje nie zmieniona i nadal będzie odbywać się przez Spring Data. 

Jako rozwiązanie logiki biznesowej, proponujemy stworzyć moduł 'kalkulator' w którym główną abstrakcją będzie oś czasu. Na niej użytkownik będzie mógł stawiać punkty które będą reprezentowały zmianę stanu jego portfela inwestycyjnego - kupno lub sprzedaż nowych akcji. Po ustawieniu wszystkich punktów, (także tych w przyszłości które będziemy predykować), aplikacja wyliczy nam zysk/stratę. System będzie liczył regresję liniową dla każdej spółki i jeżeli będzie ona dodatnia - co znaczy że akcje tej spółki GENERALNIE rosły - zasugeruje ich kupno; analogicznie dla ujemnej regresji liniowej i sugerowania sprzedaży. 

Aplikacja powinna być względnie bezstanowa, nie będziemy trzymać danych użytkownika w bazie, wszystkie dane wprowadzone przez użytkownika będą trzymane w sesji po stronie klienta. 

W checkboxach ewentualne opcjonalne ustawienia np. predykcji, sugestii.


![](https://github.com/lsmigiel/PIK-WebApp-Doc-Resources/blob/master/interfejs.png)
