#### 1. CSS getrennt
Um eine bessere Übersicht zu gewährleisten, haben wir für jede Seite einen Ordner angelegt, in denen sich die entsprechenden HTML/PHP und minimierten CSS Dateien befinden. CSS wurde im Header der HTML-Datei mittels ```<link href="nameDerCSSDatei.css" rel="stylesheet">``` eingebunden. Inline-CSS wurde nicht verwendet, um Inhalt und Präsentation zu trennen. Außerdem haben wir dadurch Zeit bei späteren Änderungen gespart.

#### 2. Responsive Design
Der Responsive Part der Designs befindet sich im unteren Teil der CSS-Dateien. Da sich in den Ordnern der einzelnen Seiten nur die minimierten CSS-Dateien befinden, haben wir ein separaten Ordner für die nicht minimierten Dateien angelegt, um deutlich zu machen, wo der Responsive Part beginnt.  

```/_nicht minimiertes css/blog_entry_style.css``` Zeile 104  
```/_nicht minimiertes css/create_entry_style.css``` Zeile 105  
```/_nicht minimiertes css/login_style.ccs``` Zeile 114  
```/_nicht minimiertes css/navi_style.css``` Zeile 135  
```/_nicht minimiertes css/overview_style.css``` Zeile 215  
```/_nicht minimiertes css/register_style.css``` Zeile 80  
```/_nicht minimiertes css/startseite_style.css``` Zeile 136  
```/_nicht minimiertes css/user_profil.css``` Zeile 158  

  
#### 3. Session (z.B. Login für Admin/User)
Der User hat die Möglichkeit sich zu registrieren, um mehrere Funktionen nutzen zu können, wie bspw. einen Blogeintrag zu erstellen. Ist der Nutzer einmal registriert, kann er sich anschließend mit seinem Username und Passwort einloggen. Der Code, der die Anmeldung bzw. Abmeldung realisiert, steht in der Datei ```/login_system/register-inc.php``` (für die einmalige Registrierung), ```/login_system/login-inc.php``` (für den normalen Login) und in ```/login_system/logout-inc.php``` (für den Logout).
 
#### 4. Datenbank-Anbindung 
Es wurde eine Datenbank mit dem Namen „login_system“ realisiert, um User und Blogeinträge zu verwalten. Die zugehörige SQL-Datei befindet sich in dem Ordner sql unter dem Namen „login_system.sql“. Im Code von bspw. ```/login_system/includes/login-inc.php```, ```/login_system/includes/register-inc.php```, ```/blog_entrys/blog_entry.php``` und ```/blog_entrys/includes/create_entry-inc.php``` wird die oben genannte Datenbank verwendet bzw. auf sie zugegriffen. 
Außerdem werden alle Passwörter gehashed, sobald sich ein User registriert hat. Das bedeutet, dass man in der Datenbank keine Einsicht in die Passwörter der User hat.
Um unsere Datenbank laufen zu lassen und diese zu testen, haben wir mit XAMPP gearbeitet.

#### 5. AJAX-Request
Das User-Profil verfügt über eine Übersicht von allen Blogeinträgen, die ein User je verfasst hat. Über die Schaltfläche „Nächster Beitrag“ wird ein AJAX-Request an die Datenbank gesendet und der nächste Beitrag wird angezeigt. Den zugehörigen Code kann man in der Datei ```/profil/ajax_profil.js``` finden. 

#### 6. Mindestens eine JS-Funktion
Alle benötigten JavaScript-Funktionen wurden in eine separate Datei ausgelagert und an das entsprechende HTML/PHP-Dokument gebunden. Die JS-Dateien lassen sich in den Ordnern der einzelnen Seiten finden, vorausgesetzt bei der Umsetzung der Seite wurde die Skriptsprache JavaScript benötigt. Es folgt eine Aufzählung der Funktionen, die mit JavaScript umgesetzt wurden und die zugehörigen JS-Dateien:  

Google Maps in ```/blog_entrys/map.js```  
Navigation in ```/navigation/navi_code.js```  
Ajax-Request in ```/profil/ajax_profil.js```  

#### 7. JS-Framework/Toolkit/Node.js mindestens einmal genutzt  
In der Datei ```/profil/ajax_profil.js``` wurde in der Funktion jQuery verwendet.

#### 8. Minimierte CSS-/JS-Datei
Die CSS- und JS-Dateien wurden mit Hilfe einer Webseite in einen Einzeiler umgewandelt: ```http://dean.edwards.name/packer/``` (für JS) und ```https://csscompressor.com/``` (für CSS). Die minimierten Dateien lassen sich in den jeweiligen Ordnern der einzelnen Webseiten finden. 

#### 9. Komprimierung mit Deflate oder GZIP via htaccess oder vorkomprimiert  
Die Komprimierung mit Deflate befindet sich in der Datei ```.htaccess-Datei```.

#### 10. Caching mit htaccess oder PHP (z.B. phpfastcache)  
Auch der Code zum Caching mit htaccess befindet sich in der Datei ```.htaccess-Datei```

#### 11. Drei Suchmaschinenoptimierungen
Bei der Beispiel-Webseite haben wir folgende Möglichkeiten zur Suchmaschinenoptimierung gefunden: 
* Es ist kein Titel im Header der Datei index.php gesetzt, dieser sollte ergänzt werden 
* Es wird iFrame verwendet, das hat den Nachteil, dass der Inhalt von der Suchmaschine ignoriert wird (Zeile 34 in index.php)
* Das Design ist nicht responsive. Das kann man der CSS-Datei /css/style.css entnehmen
* Es ist keine robots.txl und sitemap.xml im Ordner vorhanden 
* Seo.php ist (möglicherweise) ein Deadlink, weil diese Datei nicht existiert (Zeile 22 in index.php)  
* Das Logo hat keinen alt-tag (Zeile 14 in index.php)
* Die ID "mydiv" wird zweimal verwendet (Zeile 17 und Zeile 24 in index.php), alternativ müsste eine class verwendet werden 

Quellenangabe: alle Bilder sind lizenzfrei und wurden von Pexels.de bezogen.