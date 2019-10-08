# JSON Speicher
Benötigt werden JSON Speicher für
* [x] Bestellungen
* [x] Orderlog
* [x] Moneylog
* [x] Essensplan
* [ ] User ?
* [ ] Bilder -> in blob speichern als z.b. jpg

## Bestellungen
### Wochenweise
```
{
  "title": "Bestellungen/Orders",
  "day": [{
      "name": "monday",
      "order": [{
          "date": "2019-10-07T13:17:24.314Z",
          "name": {
            "firstname": "vorname",
            "lastname": "nachname"
          },
          "restaurant": "restaurant",
          "meal": "essen",
          "price": 0
        }
      ]
    }
  ]
}
```
Die Struktur ist so aufgebaut das "Day" ein Array ist, wo alle Wochentage eingetragen werden und "Day" enthält dann das Array "Order". In "Order" steht dann das genaue Datum und Uhrzeit aus Zwecken der Nachverfolgung. Mit dem Namen werden Vorname und Nachname bei jeder Bestellung gespeichert. Jede Woche wird der Alte Essensplan gelöscht, da Sowieso alles im Log gespeichert wird.
## Overview
```
{
  "title": "Übersicht/Overview",
  "day": [{
      "name": "monday",
      "type": "delfie",
      "meal": [{
          "restaurant": "restaurant",
          "name": "essen",
          "price": 0
        }
      ]
    }
  ]
}
```
Für die Overview ist ein "day" Array zuständig für die einzelnen Tage, dieser enthält den Wochentag, den "typ", der die Anzeigeart bestimmt und ein "meal" Array, das alle Informationen zu den Essen enthält.
## Orderlogs
### Monatsweise
```
{
  "title": "orderlog",
  "monthnumber": 0,
  "week": [{
      "weeknumber": 0,
      "day": [{
          "name": "monday",
          "order": [{
              "date": "2019-10-07T13:17:24.314Z",
              "name": {
                "firstname": "vorname",
                "lastname": "nachname"
              },
              "restaurant": "restaurant",
              "meal": "essen",
              "price": 0,
              "oldowe": 0,
              "newowe": 0
            }
          ]
        }
      ]
    }
  ]
}
```
Der Orderlog ist immer monatlich gespeichert. Darunter werden immer wöchentlich die Bestellungen gespeichert, aus Übersichts-Zwecken. Die Order enthält Datum und Uhrzeit, den Namen des bestellenden und Informationen über das bestellte essen, zusätzlich noch den preis, die Altschulden und die Neuschulden.
## Moneylogs
### Monatsweise
```
{
  "title": "moneylog",
  "monthnumber": 0,
  "user": [{
      "name": {
        "firstname": "vorname",
        "lastname": "nachname"
      },
      "owe": 0
    }
  ]
}
```
Der Moneylog wird auch immer monatlich gespeichert. Er enthält den aktuellen Monat und die User Informationen. Die User Informationen enthalten alle User und die Gesamtschulden für diesen Monat.