Die Architektur vom CLI besteht aus 3 wesentlichen Komponenten: 
- MusicGenerator  
Der MusicGenerator generiert die Musik. Darüberhinaus exportiert er die Musik in entweder midi,mp3 oder wav. Um die ermittelte Stimmung in die Musik einzubinden kann der MusicGenerator auf feste Musikeffekte zugreifen und in der Musik einbinden. So lösen bestimmte Wörter bestimmte Effekte in der Musik aus.
- TextAnalyzer  
Der TextAnalyzer ist für die Analyse des Textes zuständig. Er greift dabei auf den angegeben Text aus und zerlegt ihn in Sätze und Wörter. Außerdem greift der TextAnalyzer auf die Datenbank zu, um die Stimmung zu ermitteln.
- Database  
Die Datenbank vom CLI beinhaltet besonders stimmungsintensive Begriffe die einer bestimmten Stimmung zugewiesen sind. Dies ist notwendig, um die Stimmung des Textes herauszufinden.

![KomponentenÜbersichtT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur2.png)

![KomponentenÜbersichtT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur3.png)

![KlassendiagrammT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur4.png)