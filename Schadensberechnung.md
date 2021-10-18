### Einleitung

Die Schadensberechnung in Clairvoyance hängt immer von Zwei Faktoren ab: 

Zum einen von dem Schaden welcher der Angreifer ausführt.

### Skill-Schaden von Angreifer

     Skill * ( 100 + Grundstärke / 100 );
      Beispiel:

      Nahkampf-Skill = 20
      Grundstärke = 10

      20 * ( 110 / 100 ) 
      20 * 1,1 = 22
      Schaden = 22

### Rüstung des Verteidigers

     ankommenderSchaden * ( 100 / 100 + Rüstung )
      Beispiel:

      ankommenderSchaden = 22
      Rüstung = 100 ( Repräsentiert 50% Schadensreduzierung ) 
      
      22 * ( 100 / 200 )
      finaler Schaden an Einheit = 11


