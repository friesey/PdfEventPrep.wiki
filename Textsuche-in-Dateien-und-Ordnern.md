# Ziel des Programms
Der Grund für die Erstellung des Programms ist, rasch auch ordnerweise viele Dateien auf einmal nach einem bestimmten Text durchsuchen zu können und eine gescheite Ausgabe der Ergebnisse zu haben.
Die Suche für einzelne Dateien wurde in dem Programm nur deswegen auch verwirklicht, da es für einige Anwendungsfälle notwendig war, rasch zählen zu können, wie häufig ein bestimmter Text in der Datei insgesamt vorhanden ist. Da für diese Anwendungsfälle in der Regel keine XML-Ausgabe mit XSLT-Stylesheet usw. notwendig ist, sondern die Antwort einfach nur rasch und unkompliziert erfolgen soll, gibt das Programm nach dem erfolgreichen Laufen immer in einer Textbox die Information aus, wie oft der Text ingesamt gefunden wurde.
Da die Ergebnisdateien sonst zu groß werden und nicht mehr angezeigt werden können, hört sie derzeit allerdings bei 50 auf zu zählen und bricht ab. Die ersten 50 Ergebnisse werden weiterhin angezeigt.
Es ist angedacht, das in naher Zukunft zu verändern. 

# Ausgabe
Die XML-Datei ist am besten in Firefox (GoogleChrome ist vermutlich auch möglich) zu öffnen. Durch die automatisch durch das Programm erstellte XSLT-Datei wird das Ergebnis in zwei Tabellen dargestellt.

## Tabelle 1: Textsuche
[Beispiel für Tabelle 1](https://dl-web.dropbox.com/get/Public/BeispielTabelle%201.jpg?_subject_uid=53902832&w=AAAVhvjSCRHN0FlPKgZ_0pJu-GPv2soQ1ysjV6mLr3WxHg)

## Tabelle 2: Durchsuchte Dateien
[Beispiel für Tabelle 2](https://dl-web.dropbox.com/get/Public/Beispiel%20Tabelle%202.jpg?_subject_uid=53902832&w=AAByGX4uCtJhMVBx9Xt9ucTds0F45fHWVR8vBUd0FWlLAg)

## Detaillerteres Ergebnis der Textsuche
Eigentlich reicht die Tabelle 2 für das Weitersuchen, da man mit der Volltextsuche nun in den entsprechenden Dateien nach dem Text suchen kann. 
Öffnet man die XML-Datei in einem Texteditor wie notepadd, werden noch alle Treffer (bzw. die ersten 50) angezeigt inkl. Seitenangabe und Ausgabe der gesamten Zeile:

`<Dateiname>Rosetta - Improved Delivery and Viewers - White Paper.pdf</Dateiname>
<Seitenzahl>6</Seitenzahl>
<GanzeZeile>? JPEG2000 images (Modified Master) </GanzeZeile>`

Es war geplant, auch die detaillierteren Ergebnisse mittels des Stylesheets in einer übersichtlicheren Form im Browser darstellen zu können. Es ist aber recht oft so, dass der Text in der gefunden Zeile selber mit eckigen Klammern und anderen Sonderzeichen arbeitet, was zu Verarbeitungsfehlern beim Anzeigen der Datei im Browser führt. 


# Grenzen
Zurzeit wird die XML-Datei immer im durchsuchten Ordner (oder in dem Ordner, in dem die durchsuchte Datei liegt) und sie heißt stets "ErgebnisTextSuche". Wird mehrfach im gleichen Ordner gesucht, wird die Datei immer überschrieben. Um das zu verhindern, müsste die bereits vorhandene Datei vor dem erneuten Starten des Programm umbenannt oder in einen anderen Ordner verschoben werden.

