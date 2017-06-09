Uruchamianie:

### `cd src/main/webapp`
### `npm install webpack -g`
### `npm install`
### `webpack`

Naetępnie frontend zostanie uruchomiony przez Springa.

Frontend aplikacji jest oparty o framework JavaScriptu ReacjJS. Pobiera ona dane za pomocą RESTApi wystawionego przez serwer aplikacji. 
Interfejs użytkownika zapewnia korzystanie z funkcjonalności serwera, takich jak wizualizacja danych historycznych dotyczących walut, a także umożliwia wyświetlanie predykowanych wartości walut dla zadanego okresu czasu.
Interakcja z użytkownikiem odbywa się z użyciem formularza który umożliwia wybranie waluty oraz okresu początkowego i końcowego, dla których chcemy wyświetlić dane. Możliwe jest wpisanie czasu końcowego wiekszego nie czas obecny, wtedy dla czasów większych niż aktualne wyświetlone zostaną dane predykcyjne. 
Wykres jest interaktywny i umożliwia podglądanie wartości,możliwe jest także wyłączenie jego składowych za pomocą przycisków w jego górnej części.

Strona korzysta z technologii ReactJS i jest połączona na komponenty: Input,Layout oraz ChartComponent. Strona automatycznie odświeża swój stan w momencie wprowadzenia danych, a dzięki zaletą Reacta i jego wirutualnemu DOMowi, odświeżane są tylko elementy, które zostały zmienione.

Poniżej screeny z aplikacji:
![](https://github.com/piotrowskialek/PIK-WebApp/blob/master/screen.jpg)
![](https://github.com/piotrowskialek/PIK-WebApp/blob/master/screen2.png)

