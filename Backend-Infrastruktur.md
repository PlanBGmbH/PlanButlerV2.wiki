# Zusammenfassung der Backend Infrastruktur
## Anforderungen und Ziele
Die Backend Infrastruktur soll sich um die Datenhaltung, die Datenverarbeitung und das Speichern aller Vorgänge kümmern. Die Daten werden hierzu im **_JSON-Format_** in einer DocumentDB von Azure gespeichert. Da Azure API Management für ein Projekt dieser Größe aufgrund der Kosten nicht in Frage kommt, wird die Datenverarbeitung, also der Austausch zwischen Frontend und dem Datenspeicher, mittels Azure Functions statt finden. Damit Probleme beim gleichzeitigen Zugriff auf eine Resource/Datei nicht auftreten, wird die komplette Infrastruktur auf Asynchroner Basis entwickelt. 

## Verbindung einzelner Komponenten
Die MVC Applikation sendet Anfragen an eine Verteiler Logic App, welche die verschiedenen Nachrichten auf verschiedene Azure ServiceBus Queues steuert. Auf die einzelnen Queues hört dann jeweils eine Azure Function, welche die auszuführende Operation dann erledigt. Somit ergibt sich folgender Workflow:

_MVC Applikation_ --> _Queue Logic App_ --> _Azure Service Bus Queue_ --> _Azure Function_ --> _Azure CosmosDB/Azure Storage_