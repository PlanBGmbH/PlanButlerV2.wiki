## Bestellungen
### Immer eine Woche
```
{
   "title":"essensplan",
   "day":[
      {
         "name":"monday",
         "order":[
            {
               "date":"2019-10-07T13:17:24.314Z",
               "name":{
                  "firstname":"vorname",
                  "lastname":"nachname"
               },
               "meal":"essen",
               "price":0
            }
         ]
      }
   ]
}
```
Die Struktur ist so aufgebaut das "Day" ein Array ist, wo alle Wochentage eingetragen werden und "Day" enthält dann das Array "Order". In "Order" steht dann das genaue Datum und Uhrzeit aus Zwecken der Nachverfolgung. Mit dem Namen werden Vorname und Nachname gespeichert.

## Logs
```
{
   "title":"log",
   "orderlog":[
      {
         "date":"2019-10-07T13:49:45.780Z",
         "name":{
            "firstname":"vorname",
            "lastname":"nachname"
         },
         "order":{
            "name":"essen",
            "price":0
         }
      }
   ],
   "moneylog":[
      {
         "date":"2019-10-07T13:49:45.780Z",
         "name":{
            "firstname":"vorname",
            "lastname":"nachname"
         },
         "value":0,
         "oldcredit":0,
         "credit":0
      }
   ]
}
```
Der Log ist so aufgebaut das Geld Transaktionen sowie Essensbestellungen in einem gespeichert werden, überall wird das Datum hinzugefügt um schauen zu können wann die Transaktion vollzogen wurde.