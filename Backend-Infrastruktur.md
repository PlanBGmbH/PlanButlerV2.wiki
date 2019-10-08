# Zusammenfassung der Backend Infrastruktur
## Anforderungen und Ziele
Die Backend Infrastruktur soll sich um die Datenhaltung, die Datenverarbeitung und das Speichern aller Vorgänge kümmern. Die Daten werden hierzu im **_JSON-Format_** in einer DocumentDB von Azure gespeichert. Da Azure API Management für ein Projekt dieser Größe aufgrund der Kosten nicht in Frage kommt, wird die Datenverarbeitung, also der Austausch zwischen Frontend und dem Datenspeicher, mittels Azure Functions statt finden. Damit Probleme beim gleichzeitigen Zugriff auf eine Resource/Datei nicht auftreten, wird die komplette Infrastruktur auf Asynchroner Basis entwickelt. 

## Verbindung einzelner Komponenten
Die MVC Applikation ruft das Azure API Management auf, welches eine GET API und mehrere PUT APIs hält. Die GET API greift direkt auf den Blob Storage zu, da dort keine asynchrone Zugriffsweise notwendig ist. Die PUT APIs leiten jeweils auf eine ServiceBus Queue weiter, auf welche dann eine Azure Function Instanz (Als Singleton) als Trigger hört und die Datenverarbeitung asynchron verarbeitet. 

**GET OPERATION:** _MVC Application_ --> _Azure API Management_ --> _Blob Storage_

**PUT OPERATIONS:** _MVC Application_ --> _Azure API Management_ --> _Azure ServiceBus Queue_ --> _Azure Functions als Singleton Instanz_ --> _Azure Blob Storage_

## Begründung der Auswahl dieser Infrastruktur und der Services
