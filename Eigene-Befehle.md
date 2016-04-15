# Eigene Befehle
*./commands/customCommands.js*

1. [Befehle erstellen/bearbeiten](#befehle-erstellenbearbeiten)
2. [Aliase](#aliase)

---
## Befehle erstellen/bearbeiten

* Hinzufügen: (*Moderatoren*)

        !addcom <Befehl> <Text>

* Ändern: (*Moderatoren*)

        !editcom <Befehl> <Text>

* Löschen: (*Moderatoren*)

        !delcom <Befehl>

* Rechte für Befehl ändern: *Administratoren*
  
        !permcom <Befehl> <Rechtegruppe> 

[*Rechtegruppen*: Viewer (7), Regular (6), Subscriber (3), Moderator (2), Administrator (1), Broadcaster (0)]

### Wildcards für `<Text>`
`(sender)` = derjenige der den Befehl ausgeführt hat  
`(@sender)` = so. mit @ vor Name  
`(touser)` = eine andere Person (wird durch sender ersetzt, falls nicht angegeben)  
`(random)` = eine zufällige Person im Kanal  
`(uptime)` = Stream Uptime, falls offline: "Stream ist offline".  
`(game)` = Das aktuell auf twitch eingestellte Spiel.  
`(status)` = Streamtitel  
`(count)` = Wie oft dieser Befehl bereits verwendet wurde  
`(pointname)` = Schoki

### Beispiel
    !addcom slap (sender) haut (touser) eins über die Rübe.
    Hans: !slap Peter Stahlrohr
    Bot: Hans haut Peter eins über die Rübe.
  
## Aliase

* Hinzufügen: (*Moderatoren*)

        !aliascom <Alias> <Befehl>

* Löschen: (*Moderatoren*)

        !delalias <Alias>
    
### Beispiel
	!addcom kappa Kappa 123
	!aliascom keepo kappa
    !keepo 
	Bot: Kappa 123
