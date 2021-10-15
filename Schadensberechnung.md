### Einleitung

Die Schadensberechnung in Clairvoyance hängt immer von Zwei Faktoren ab: 

Zum einen von dem Grundwert der Einheit, zum anderen von der Art des Skills. Physische angriffe, sowie Nahkampf, skalieren immer auf Stärke. Angriffe wie Zauber oder Heilungen skalieren auf der Fähigkeitsstärke.

Es gibt ebenfalls Möglichkeiten Schaden zu reduzieren. Die Schadensreduzierung skaliert nur mit dem Wert Grundrüstung.

### Nahkampf

     Grundschaden * ( 100 + Grundstärke / 100 );
      Beispiel:

      Grundschade = 20
      Grundstärke = 10

      20 * ( 110 / 100 ) 
      20 * 1,1 = 22`
      Schaden = 22


### Fähigkeitsschaden

      Grundschaden * ( 100 + Grundfähigkeitsstärke / 50 );
      Beispiel:

      Grundschade = 20
      GrundFähigkeitsstärke = 10

      20 * ( 110 / 100 ) 
      20 * 1,1 = 22`
      Schaden = 22