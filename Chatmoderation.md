# Chatmoderation
*./core/chatModeration.js*

1. [QuickMod Befehle](#quickmod-befehle)
2. [Anti-Link Bekämpfung](#anti-link-bekämpfung)
3. [Zeichen/Spamerkennung](#zeichenspamerkennung)
4. [Ausnahmeregelungen](#ausnahmeregelungen)
---

**Vorsicht:** Der Bot beherrscht einige, mächtige Spambekämpfungsfunktionen, falsch konfiguriert hat er das Potential in Sekunden den Chat leerzuräumen.

* Zeigt Hilfe zu allen Moderationsfunktionen
        !moderation 

## QuickMod Befehle

Diese Funktionen erlauben es die Moderation via Bot fernzusteuern, dh. auch Botadmins, die nicht Channel-Mod Status haben, haben hier Zugriff. Deshalb sind die Timeouts begrenzt und die Ban-Funktion deaktiviert.

* Nachrichten eines Users aus dem Chat Löschen [entspr. einem timeout für 1 sek.]

        !clr <User>
* Löscht alle Chatnachrichten eines Users und bannt ihn **temporär**. (Standardwert: 1 Minute)

        !to <User> [Zeit in Sekunden]
* Timeout/Ban aufheben

        !unban <User>

## Anti-Link Bekämpfung

Posts eines User mit einem Link/etwas Linkähnliches werden aus dem Chat entfernt. (Timeout 1 Sekunde)

* Linkerkennung (de-)aktivieren

        !moderation links <on/off>
        
* Link zur Whitelist hinzufügen

        !whitelist add <Link> [nur die Domain verwenden: zB. *google.de*]
        
* Link von der Whitelist entfernen

        !whitelist remove <Link>
        
* Links anzeigen

        !whitelist show
        
* Nachricht des Bots, wenn ein Link gepostet wird

        !moderation linksmessage
        
* Einem User temporär erlauben einen Link zu posten (300 Sekunden) 
 
        !permit <User>

## Zeichen/Spamerkennung

Neben der Linkerkennung, können auch Worte, Sätze, Sonderzeichen, Emotes automatisch moderiert werden.
Für kleine Kanäle unter 1.000 User aber kaum sinnvoll.

Details siehe `!moderation`


## Ausnahmeregelungen

Benutzergruppen können von der Botmoderation ausgenommen werden.
[Derzeit für Subscriber aktiv.]

* Subscribergruppe ausnehmen

        !moderation subscribers  <true/false>
        