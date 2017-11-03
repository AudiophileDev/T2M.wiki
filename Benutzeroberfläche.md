# Einführung Benutzeroberfläche

Um eine geeignete Testumgebung für das T2M Tool bereitstellen zu können wurde ein Benutzeroberfläche und ein Backend Server in Form einer Nachrichtenwebseite erstellt. Diese Komponente ermöglicht dem Benutzer eine Graphische Oberfläche um vorgefertigte oder selbst definierte Nachrichtenartiekl durch das T2M Tool analysieren zu lassen und die daraus resultierenden Audiodatein direkt im Browser abzuspielen. Dies ermöglicht dem Benutzer einen schneller Einstieg in das T2M Tool ohne einen Download betätigen zu müssen.

Im folgenden wird der technische Aufbau des Backend Webservers und der dazugehörigen Frontend Weboberfläche beschrieben.

# Frontend
## Einführung
Um die Entwicklung des Frontends zu vereinfachen wird eine sogenannte "Template Engine" verwendet. Diese erlaubt es eine HTML Seite Serverseitig zu generieren und mit Inhalten zu füllen bevor sie an den Benutzer gesendet wird. 

## Vorraussetzungen
* [pug.js (2.0.0)](https://github.com/pugjs/pug)

## Aufbau
### Frame
Jede Seite des Frontends wird von einem Frame umgeben. Dieses Frame beihaltet alle grundlegenden Headerinformationen wie den Titel und das charset der Webseite. Zudem wird die Bootstrap Bibliothek und JQuery als Skript eingebunden.

In dem Body des Frames wird ein Container angelegt indem alle Inhalte der Seite angezeigt werden. Zunächst wird immer die Navbar angezeigt, darunter dann der Content block.

```javascript
    doctype
    html( lang="en" )
        head
            title T2M Newssite
            meta( charset='utf-8' )
            meta( http-equiv='X-UA-Compatible', content='IE=edge' )
            meta( name='viewport', content='width=device-width, initial-scale=1.0' )
            //- Bootswatch Theme
            link(href="//maxcdn.bootstrapcdn.com/bootswatch/3.3.0/flatly/bootstrap.min.css", rel="stylesheet")
            script( src='//cdnjs.cloudflare.com/ajax/libs/Chart.js/2.6.0/Chart.bundle.min.js' )
            script( src='//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js' )
            script( src='//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/js/bootstrap.min.js' )


        body(style="padding-bottom:10rem;")
            .container
                include navbar
                block content
```

### Navbar
Die navbar bietet einen einfachen Weg um die Testseite zu navigieren. Sie besteht aus 4 Mixins.

```javascript
    include navbar-mixins

    +navbar("AudioPhile T2M")
        +navbar-link("Home", "/", "active")
        +navbar-link("Playground", "/playground")
        +navbar-link("Support", "#")
```

Diese Mixins stellen einen einfacvhen Weg da um Pug Code wieder zu verwenden. Die Navbar Mixins werden folgendermaßen definiert.

```javascript
    mixin navbar(name)
        nav.navbar.navbar-default
            .container
                .navbar-header
                    a.navbar-brand #{name}
                .collapse.navbar-collapse
                    ul.nav.navbar-nav
                        block

    mixin navbar-dropdown(name)
        li.dropdown
            a(href="#", class="dropdown-toggle", data-toggle="dropdown", role="button") #{name}
                ul.dropdown-menu
                     block

    mixin navbar-link(name, link, active)
        li(class=active)
            a(href=link) #{name} 
```

Mehr Infos über Mixins sind [hier](https://pugjs.org/language/mixins.html) zu finden.

### Artikel
Ähnlich der Navbar werden Mixens auch bei Artikeln verwendet. Es wird zwischen Zwei Darstellungsarten von Artikeln unterschieden: Den Kurzfassungen der Artikel auf der Root-Seite (article) und einer ausführlichen Artikelbeschreibung (full_article). Beide werden in einem Bootstrap-Panel dargestellt, jedoch hat der kurze article nur einen Ausschnitt des Textes. Der Title verlinkt auf die full_article Version des Artikels. Zudem ist ein Button im Panel Kopf um die T2M Sounddatei zu generieren. Bei dem full_article wird der gesammte Text des Artikels angezeigt. Zudem wird entweder ein Button in dem Heading angezeigt um die T2M Sound Datei zu generieren (sollte diese noch nicht generiert worden sein) oder ein Audio Control um die Sounddatei abzuspielen (sollte diese schon generiert worden sein)

```javascript
    mixin article(id, title, content)
        .panel.panel-default
            .panel-heading
                a(href="/articles/" + id) #{title}
                .pull-right
                    form(action="/playground/submit" method="post")
                        input.form-control(type="hidden" id="title" name="Title" value={title}.title)
                        textarea(style="display:none" id="Text" class="form-control" rows="10" name="Text") #{content}
                        button.btn.btn-default(type="submit" value="submit") Listen to T2M

            .panel-body #{content}

    mixin full_article(title, content, soundFile)
        .panel.panel-default
            .panel-heading
                h1 #{title}
                if !soundFile
                    form(action="/playground/submit" method="post")
                        input.form-control(type="hidden" id="title" name="Title" value={title}.title)
                        textarea(style="display:none" id="Text" class="form-control" rows="10" name="Text") #{content}
                        button.btn.btn-default(type="submit" value="submit") Listen to T2M
            .panel-body
                if soundFile
                    audio(controls autoplay)
                        source(src=soundFile type="audio/wav")
                .padder
                p #{content}
```
Die Root-Seite gibt zeigt eine Liste mit allen gespeicherten Artikeln in Kurzform dar.

# Backend Webserver
## Einführung

Das Backend wird in Form eines Node.js Webservers mit dem Express Framework bereitgestellt. 

## Vorraussetzungen
* [Node.js (8.8.1)](https://nodejs.org)
* [Express.js (4.16.0)](https://expressjs.com/)
* [body-parser (1.18.2)](https://github.com/expressjs/body-parser)

## Routing Pfade
Alle Pfade welche durch den Browser aufgerufen werden können und die dazugehörigen antworten müssen dem express framework bekannt gemacht werden. Es wird hier zwischen zwei Arten von Aufrufen unterschieden: HTTP-GET und HTTP-POST. Die GET Methode wird ausschließlich für den Aufruf von neuen Seiteninhalten verwenden, die POST Methode wird verwendet um Textdaten von dem Webinterface an das Backend zu versenden. Jeder Pfad bekommt 2 Parameter mit denen die Anfrageparameter ausgelesen werden können (req), und die Antwort erstellt werden kann (res).

### HTTP-Get
Der Standardpfad wird aufgerufen wenn der Benutzer das erste Mal auf die Webseite gelangt. Dieser Pfad fürht zu einer "Index" Seite, welche eine Liste mit Artikeln darstellt.

```javascript
    app.get("/", function(req, res){
        res.render("index", {
            articles: contentHandler.getArticles()
        })
    });
```

Sobald der Benutzer einen Artiekl ausgewählt hat wird dieser in einer "Artikelsicht" einzeln dargestellt. Hierzu wird die ID des ausgewählten Artikels an den Router weiter gegeben, welche den Artikel dann aus dem ContentHandler laden kann und an den Renderer der "Artikelsicht" weiterleiten kann.

```javascript
    app.get("/articles/:id", function(req, res){
        var articleID = req.params.id;
        res.render("article", {
            article: contentHandler.getArticle(articleID)
        });
    });
```

Sollte der Nutzer den "Playground" aus der Menüleiste aussuchen wird dieser angezeigt.

```javascript
    app.get("/playground", function(req, res){
        res.render("playground");
    });
```

Um eine generierte (Und damit auf dem Backend-System liegende) Sound-Datei von dem Media Player des Browsers angefordert so muss diese als Datei zurückgegeben werden.

```javascript
    app.get("/SoundFiles/:fileName", function(req, res){
        let fileName = req.params.fileName;
        res.sendFile(__dirname + "/SoundFiles/" + fileName);
    });
```



### HTTP-Post

```javascript
    app.post("/playground/submit", function(req, res){
        var requestOptions = T2M.getRequestOptions(req.body);
        T2M.createSoundFile(requestOptions, function (error, pathToSoundFile) {
            if(error !== null){
                return res.send("Error occurred creating sound file: " + error);
            }
            //return res.send("Created sound file: " + pathToSoundFile);
            res.render("playgroundPlayer", {
                title: requestOptions.title,
                text: requestOptions.text,
                pathToSoundFile: "/" + pathToSoundFile
            })
        });
    });
```

## Content Handler

## T2M Modul