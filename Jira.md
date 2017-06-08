Wystawiona na porcie 8081 na pik07.
loginy jak ze slacka.

Boards->PIKBoard

1. Tworzymy sprint jeżeli jeszcze go nie ma.
2. Zakładamy task lub bierzemy z backloga.
3. Przypisujemy do siebie -> IN PROGRESS
4. Po implementacji u siebie na feature branchu (`git checkout -b nazwa_ticketu_z_jiry`) pushujemy do repo NA TĄ SAMĄ GAŁĄŹ.
5. Przerzucamy na code rewiev i zakładamy PR na githubie.
6. Jeżeli buduje się i przechodzą testy to prosimy kogoś o rewiev i przetestowanie pamiętając o przesunięciu taska 
   na 'Tests'.
7. Po testach przerzucamy task na 'Documentation' i uzupełniamy wiki na githubie.
8. Przenosimy task na 'Done'
9. GOTO 1;

Jeżeli się korkuje na testach, rewiev czy dokumentacji to zamiast implementować nowe featury trzeba się przerzucić na zakorkowany stan.
