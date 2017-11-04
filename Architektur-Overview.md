Bei der Architektur von T2M wurden die folgende List zur Hilfe genutzt:

* [T2M CLI](https://github.com/AudiophileDev/T2M/wiki/Klassendiagramm-T2M-CLI)(Java)
  * Musik
    * Rhythmus
    * Melodie
    * Harmonie
    * Effekte
    * Rhythmusgruppen
    * Instrumentation
    * Tonart
    * Lautstärke
    * Tonhöhe
    * Tempo
  * Textanalyse
    * Datenbank vergleich
    * Stimmung ermitteln
    * einteilen in Sätze und Wörter
* [T2M Webserver](https://github.com/AudiophileDev/T2M/wiki/WebserverArchitektur)(JavaScript)
  * Implementierung von T2M

Demnach sind wir auf die vorläufige Architektur gekommen: 

![Architektur1](https://github.com/AudiophileDev/T2M/blob/master/images/architektur1.png)

Die Architektur von T2M unterteilt sich in das [T2M Command Line Interface](https://github.com/AudiophileDev/T2M/wiki/Composer) und den [Webserver](https://github.com/AudiophileDev/T2M/wiki/Benutzeroberfläche) zu Testzwecken.