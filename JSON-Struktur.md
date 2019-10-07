# JSON Speicher
Benötigt werden JSON Speicher für
* [x] Bestellungen
* [x] Logs
* [x] User (not done yet)
* [x] Essensplan
* [x] Bilder -> base64 json

## Bestellungen
### Immer eine Woche
```
{
   "title":"Bestellungen/Orders",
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
Die Struktur ist so aufgebaut das "Day" ein Array ist, wo alle Wochentage eingetragen werden und "Day" enthält dann das Array "Order". In "Order" steht dann das genaue Datum und Uhrzeit aus Zwecken der Nachverfolgung. Mit dem Namen werden Vorname und Nachname bei jeder Bestellung gespeichert. Jede Woche wird der Alte Essensplan gelöscht, da Sowieso alles im Log gespeichert wird.

## Logs
```
{
  "title": "log",
  "orderlog": {
    "week": [
      {
        "weeknumber": 0,
        "parameter": [
          {
            "date": "2019-10-07T13:49:45.780Z",
            "day": "monday",
            "name": {
              "firstname": "vorname",
              "lastname": "nachname"
            },
            "order": {
              "name": "essen",
              "price": 0
            }
          }
        ]
      }
    ]
  },
  "moneylog": {
    "week": [
      {
        "weeknumber": 0,
        "parameter": [
          {
            "date": "2019-10-07T13:49:45.780Z",
            "day": "monday",
            "name": {
              "firstname": "vorname",
              "lastname": "nachname"
            },
            "value": 0,
            "oldcredit": 0,
            "credit": 0
          }
        ]
      }
    ]
  }
}
```
Der Log ist so aufgebaut das Geld Transaktionen sowie Essensbestellungen in einem gespeichert werden. Um leichter die richtige Woche heraussuchen zu können ist ein "weeknumber" Parameter angegeben so kann man z.B. die Kalenderwoche 12 leicht heraussuchen. Überall wird das Datum hinzugefügt um schauen zu können, wann die Transaktion vollzogen wurde.