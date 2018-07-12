# children
liefert die einzelnen Ergebnisse unterhalb der angestrebten Struktur zurück; Zum Beispiel  z.B. bundesland, wahlkreis, stimmbezirk, wahllokal, etc.

Bsp.: ?children=stimmbezirk, ?children=bundesland;05,10102,10103 ?children=stimmbezirk;10101,10102,10103

# set 
schränkt die children ein; kommasepariert; macht nur zusammen mit children Sinn; wird ansonsten ignoriert

Bsp.: ?children=stimmbezirke&set=10101,10102,10103,10104

# format

erlaubt unterschiedliche Formatierungen zu berücksichtigen (json, geojson, csv, etc.). Standartmäßig wird JSON ausgelierfert, bei Strukturdaten GeoJSON. Einerseits können so komplexe Datenstrukturen abgebildet werden, es besteht aber auch die Möglichkeit JavaScript/ dokumentenorientiert Daten auszuliefern. Es ist aber auch möglich, weitere Formate, wie z.B. csv anzubieten.

Bsp.: ?format=csv

# simplify

vereinfachte GeoJSON Daten; Dies betrifft vor allem strukturelle Daten. Diese werden per default in vollem Umfang ausgeliefert. Um Datenkapazität zu sparen, können vereinfachte Datenstrukturen zurückgeliefert werden. Dieser Filter funkioniert nur bei format=geojson

Bsp.: ?simplify=1, ?simplify=10, ?simplify=100

# stimme

erlaubt es das Ergebnis ggf. auf eine Stimme zu filtern; z.B. erststimme, zweitstimme; 

Bsp.: stimme=erststimme, stimme=erststimme,zweitstimme

# partei

erlaubt es auf Parteien zu filtern; Dabei können mehrere Parteinamen kommasepariert angegeben werden. Die möglichen Werte werden separiert zur Verfügung gestellt.

Bsp.: partei=SPD,CDU,FDP

# absolut

Standartmäßig werden prozentuale Werte zurückgeliefert. Der Filter 'absolut' ermöglicht es die absoluten Werte zurückzuliefern. Die Filtereinstellung '2' liefert sowohl die Verhältniswerte, als auch die absoluten Werte zurück.

Bsp.: ?absolut=0, ?absolut=1, ?absolut=2

# wahlbeteiligung

erlaubt es die Wahlbeteiligung zu berücksichtigen; Normalerweise werden die Wahlergebnisse ohne Rücksicht auf die Wahlbeteiligung ausgegeben. Standard-Wert ist '0', d.h. die Wahlbeteiligung wird nicht berücksichtigt. Mit dem Wert '1' wird nur die Wahlbeteiligung zurückgeliefert. Der Wert '2' liefert die Wahlergebnisse mit der Wahlbeteiligung, sozusagen als eigene Partei zurück. Die Wahlergebnisse der Parteien werden entsprechend angepasst.

Bsp.: ?wahlbeteilung=0, ?wahlbeteilung=1, ?wahlbeteilung=2

# datum

das Datum filtert nach dem Datum; per default werden Informationen zur letzten Wahl ausgeliefert; Mit diesem Filter können die Wahlergebnisse einer Wahl zu einem bestimmten Datum zurückgegeben werden. Das Datum wird in der Form yyyy-MM-dd angegeben. Es ist möglich, z.b. für die Vergleichbarkeit mehrere Wahltermine kommasepariert anzugeben. Es können ein vereinfachtes Datum angegeben werden. Mit '2018' werden die Wahlergebnisse des Jahres 2018 zurückgeliefert. Wurde im angegebenen Jahr mehr als einmal gewählt, werden alle Ergebnisse ausgeliefert.

Bsp.: datum=2018-09-24; datum=2018-09-24,2017-09-24