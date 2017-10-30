# Einführung Benutzeroberfläche

Um eine geeignete Testumgebung für das T2M Tool bereitstellen zu können wurde ein Benutzeroberfläche und ein Backend Server in Form einer Nachrichtenwebseite erstellt. Diese Komponente ermöglicht dem Benutzer eine Graphische Oberfläche um vorgefertigte oder selbst definierte Nachrichtenartiekl durch das T2M Tool analysieren zu lassen und die daraus resultierenden Audiodatein direkt im Browser abzuspielen. Dies ermöglicht dem Benutzer einen schneller Einstieg in das T2M Tool ohne einen Download betätigen zu müssen.

Im folgenden wird der technische Aufbau des Backend Webservers und der dazugehörigen Frontend Weboberfläche beschrieben.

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
    app.get("/", function(req, res){
        res.render("index", {
            articles: contentHandler.getArticles()
        })
    });

Artikel

    app.get("/articles/:id", function(req, res){
        var articleID = req.params.id;
        res.render("article", {
            article: contentHandler.getArticle(articleID)
        });
    });

Soundfile

    app.get("/SoundFiles/:fileName", function(req, res){
        let fileName = req.params.fileName;
        res.sendFile(__dirname + "/SoundFiles/" + fileName);
    });

Playground

    app.get("/playground", function(req, res){
        res.render("playground");
    });


### HTTP-Post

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

## Content Handler

## T2M Modul

# Frontend
## Einführung

## Vorraussetzungen
* [pug.js (2.0.0)](https://github.com/pugjs/pug)

## Aufbau
