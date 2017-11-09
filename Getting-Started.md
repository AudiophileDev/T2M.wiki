Das T2M Command Line Interface ist das go-to tool zum generieren von textbasierter Musik. Du kannst den Entwicklungsstand auf [Github](https://github.com/AudiophileDev/T2M) verfolgen.

### Installation:

1. Lade die T2M.zip [hier](https://github.com/AudiophileDev/T2M/archive/master.zip) herunter
2. Entpacke die .zip Datei
3. Rufe die App über die Kommandozeile auf

### Usage

Zum benutzen vom T2M CLI:  
  
`java -jar T2M.jar <articlefile> <outputfile> <databasefile> -o <output type>`

Zusätzlich kann man noch _"precise search"_ mit dem Argument "-p" aktivieren:  
  
`java -jar T2M.jar <articlefile> <outputfile> <databasefile> -o <output type> -p`

Beispiel:  
  
`java -jar T2M.jar Artikel1.txt C:\Desktop database.csv -o mp3 -p`
  
mehr zu [Precise Search](https://github.com/AudiophileDev/T2M/wiki/Database)

### Output type
  
Als Ausgangsdatei kann man zwischen den Musikformaten _.mp3 .mid .wav_ entscheiden  
