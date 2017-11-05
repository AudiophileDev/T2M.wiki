Die Architektur vom CLI besteht aus 3 wesentlichen Komponenten: 
- MusicGenerator  
Der MusicGenerator generiert die Musik. Darüberhinaus exportiert er die Musik in entweder midi,mp3 oder wav. Um die ermittelte Stimmung in die Musik einzubinden kann der MusicGenerator auf feste Musikeffekte zugreifen und in der Musik einbinden. So lösen bestimmte Wörter bestimmte Effekte in der Musik aus.
- TextAnalyzer  
Der TextAnalyzer ist für die Analyse des Textes zuständig. Er greift dabei auf den angegeben Text aus und zerlegt ihn in Sätze und Wörter. Außerdem greift der TextAnalyzer auf die Datenbank zu, um die Stimmung zu ermitteln.
- Database  
Die Datenbank vom CLI beinhaltet besonders stimmungsintensive Begriffe die einer bestimmten Stimmung zugewiesen sind. Dies ist notwendig, um die Stimmung des Textes herauszufinden.

![KomponentenÜbersichtT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur2.png)

Um die vorher benannten Ziele wie Wartbarkeit und Skalierbarkeit zu gewährleisten haben wir die Komponenteübersicht weiter aufgeschlüsselt in mehrere kleinere Komponenten. So wurden spezielle Funktionen in weitere Komponenten ausgelagert. 
- TextAnalyzer  
Der TextAnalyzer wurde aufgeteilt in Sentence und Wordanalyzer. Diese benutzen beide den WordSplitter der, wie der Name vermuten lässt, die Sätze in Wörter gliedert. Der TextAnalyzer übergibt dann an den Composer (vorher MusicGenerator) ein Objekt (AnalyzedText) das alle notwendigen Parameter enthält, die zum generieren der Musik benötigt werden.
- MusicGenerator  
Der MusicGenerator wurde aufgeteilt in ein Composer, der alles zusammenführt und die Musik zum exportieren an den MusicWriter gibt, ein RythymGenerator, der den Rhythmus generiert, Effekte, der die Effekte aus der Datenbank lädt, und MelodyGenerator, der die Melodie erstellt.
- Databse
Die Datenbank bekommt zusätzlich noch ein DatabaseHandler der notwendig für die Zugriffe auf die Datenbank ist.

So wird die Komponentenübersicht zu folgender:

![KomponentenÜbersichtT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur3.png)

![KlassendiagrammT2MCLI](https://github.com/AudiophileDev/T2M/blob/master/images/architektur4.png)