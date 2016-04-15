# Wettsystem
*./systems/betSystem.js*

1. [Beschreibung](#beschreibung)
1. [Modfunktionen](#modfunktionen)
1. [Plebfunktionen](#plebfunktionen)
---
## Beschreibung
Alle Einsätze werden in einem *Pot* gespeichert. Alle Teilnehmer, die richtig getippt haben, bekommen abhängig von ihrem Einsatz ihren Anteil vom Pot ausgezahlt. Es gibt derzeit keine Bonusschoki für einen richtigen Tipp.  

Bei der Auflösung der Wette wird die Auszahlungsquote angezeigt.

#### Beispiel

> Peter wettet **50** auf **1**, Paul wettet **50** auf **1**,  Hans wettet **50** auf **2**  
> Gewinnt **1** bekommen Peter und Paul jeweils **75** ausgezahlt (Quote 1.5)  
> Gewinnt **2** bekommt Hans **150** ausgezahlt (Quote 3)  

## Modfunktionen

* Wette starten (*Moderatoren*)

        !bet start <Option1> <Option2> <Option3> ...
        
* Vorgefertigte Wetten starten (*Moderatoren*)

        !bet dota
        !bet arena
        
* Wettannahme schliessen (*Moderatoren*)

        !bet close
* Wette auflösen (*Moderatoren*)

        !bet end <Option>
        
* Wette jederzeit abbrechen (*Moderatoren*)

        !bet abort

## Plebfunktionen

* Wettfunktionen anzeigen

        !bet

* Wette abgeben

        !bet <Einsatz> <Option>

* Status/Letzte Wette anzeigen [derzeit nicht aktiv]

        !bet results
