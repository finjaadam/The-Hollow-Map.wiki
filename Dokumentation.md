Das Spiel basiert auf der Godot Engine 4.6.2

# Multiplayer und Networking

Ansprechpartner – Lâm

Multiplayer und Networking funktioniert in unserem Spiel über [GodotSteam](https://godotsteam.com/), eine Extension die mehrere Skripts enthält, um direkt mit der [Steamworks SDK](https://partner.steamgames.com/doc/sdk) zu kommunizieren. **Steam** von Valve stellt mit der **Steamworks SDK** ein starkes Tool bereit, um in unserem Fall die Verbindung zwischen Spielenden auf eine _einfachere™_ Art und Weise umzusetzen (ohne viel Low-Level-Network-Knowledge).

## Wie Multiplayer testen

Aktuell funktioniert Multiplayer mit einem LobbyID-System und läuft wie folgt ab:

> [!IMPORTANT]
> Zum Testen vom Multiplayer werden **2 Geräte** (mit neustem Projekt-Stand) mit jeweils **unterschiedlichen** Steam Accounts benötigt.

1. Beide müssen **Steam** auf ihrem Gerät gestartet haben (sonst kann nicht auf SteamworksSDK zugegriffen werden)
2. Beide starten das Spiel
3. P1 hostet ein Spiel. (Alte Version: nimmt sich LobbyID aus der Godot Konsole)
4. P2 joined dem Spiel über die Serverliste (Gibt die LobbyID manuell ein und joined)
5. Wenn alles klappt sollten sich beide sehen und jeder kann jeweils einen Charakter bewegen

Aktuell ist jeder erstellte Server frei zugänglich.

## Was brauchen die einzelnen Szenen + Scripts damit Multiplayer funktioniert

- Die `World` Node in `world.tscn` nimmt eine `Player`-Scene im Editor an --> Player Szene ist das all-in-one Paket was jeder Spielende bekommt (Camera, Controls, Audio, ...)
- In `world.tscn` gibt es ein `MultiplayerSpawner` Node, der benötigt ebenfalls in der `Autospawn-List` die `player.tscn`-Szene

---

# Proximity Voice Chat

Ansprechpartner - Lâm

Auch in diesem Bereich rettet die GodotSteam-Library (durch SteamworksSDK) den Tag. Sie kümmert sich auch hier um das ganze Low-Level-Handling von Audio-Übertragung, wodurch nur noch das Handling von 3D Audio durch Godot gemacht werden muss.

Aktuell kann im `AudioController` Node folgende Variablen eingestellt werden:
- `voice_max_distance` = Beschreibt maximale Distanz zwischen 2 Playern, wo man sich noch hören kann (danach hört man absolut nichts mehr)
- `voice_unit_size` = Beschreibt wie schwach die Abnahme der Lautstärke bis zur `max_distance` ist. A.k.a. höher = man hört bis knapp zur max_distance andere lauter (glaube ich)

Für mehr Infos [die docs abchecken](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html).

Aktuell fehlt es noch an wichtigen Funktionen wie:
- Reverb in Höhlen
- Push-To-Talk
- Im Menü richtiges Mikro auswählen (aktuell kann das nur im Godot Editor gemacht werden)

---

# Infrastruktur und Menü

Ansprechpartner - Janek

Die Infrastruktur des digitalen Spiels versucht, eine Balance zwischen Simplizität und Verständlichkeit zu finden. Sie ist inspiriert vom [Godot Starter Kit by redflare](https://forum.godotengine.org/t/godot-4-4-1-starter-kit-full-project-structure-ready-to-play-menus/120423).

## Globale Funktionalitäten

Durch die AutoLoad-Funktionalität von Godot werden drei Skripte und deren Funktionen global bereitgestellt. Die Funktionalitäten werden im folgenden kurz erklärt.

- `SceneLoader.gd` stellt Funktionen bereit, die das wechseln zwischen Szenen verwalten. Dabei können Wartezeiten mit einem Ladebildschirm überbrückt werden.

> [!IMPORTANT]
> Jeder Szenenwechsel sollte mittels des SceneLoaders vorgenommen werden.

- `SaveData.gd` und `Settings.gd` ermöglichen es, von überall Daten session-übergreifend zu speichern. Die Daten werden in eine JSON-Datei gespeichert, und können nach bedarf gelesen und geschrieben werden. In die SaveData kommen Informationen zum Spieler wie der Anzeigename oder die Anzahl der gewonnenen Spiele. In die Einstellungen kommen ... die Einstellungen (Fullscreen, Lautstärke etc.).

# Karte

Ansprechpartner - Oliver

Die Karte stellt eine dunkle schaurige Höhle dar, die in ihrem Aufbau von der Karte "Skeld" aus dem Spiel Among Us inspiriert ist. 
Im Ordner 'map' findet sich ein 3D-Modell der Karte und die dazugehörige Textur.
- modular-cave-final.glb
- modular-cave-final_cave3_копия.png

> [!IMPORTANT]
> Licht von außerhalb der "Höhle" scheint in sie herein. Auf Sonnenlicht (DirectionalLight3D) sollte daher verzichtet werden...

Eine Beispielszene befindet sich im 'res' Ordner: example_map.tscn

Die Karte wurde aus diesem tile set von Sketchfab erstellt: 
https://sketchfab.com/3d-models/modular-caves-66d33b65d4fc471db78a7e4da2232623

## Begehbarkeit der Karte

Die Begehbarkeit muss noch getestet werden!

Aktuelle Importeinstellung von modular-cave-final.glb:
- generate physics
- Body-Type: StaticBody3D
- Shape-Type: Trimesh
