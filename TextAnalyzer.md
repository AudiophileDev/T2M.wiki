Der TextAnalyzer zerteilt den Text in Sätze und Wörter. Desweiter berechnet er die durchschnittliche Wortlänge und jeder Satz wird individuell analysiert.

Alle Sätze werden zerteilt und in ein String Array geladen.
```java
String[] sentencesList = splitSentences(text);
```
Danach wird die durchschnittliche Wortlänge berechnet.
```java
 for (int i = 0; i < sentences.length; i++) {
            this.sentences[i] = new Sentence(sentencesList[i]);
            float avg = sentences[i].getAvgWordLength();
            this.avgWordLength[i] = Float.isFinite(avg) ? avg : 0;
}
```