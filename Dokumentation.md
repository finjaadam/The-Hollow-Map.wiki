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
3. P1 hostet ein Spiel und rrhält eine LobbyID (aktuell nur in der Godot Konsole zu sehen)
4. P2 joined dem Spiel in dem die LobbyID eingegeben wird
5. Wenn alles klappt sollten sich beide sehen und jeder kann jeweils einen Charakter bewegen

## Was brauchen die einzelnen Szenen + Scripts damit Multiplayer funktioniert

- `Networking.gd` nimmt eine `player_scene` an --> Das sollte unser All-in-one-Character (eingebette Bewegung, Kamera) die jeder der joined bekommt --> Ob es sich jz um "Player" oder "Monster" handelt muss glaube später entschieden werden
- `Menu.gd` braucht eine "Welt-Szene" wo die ganze Action sich abspielt und wo die Player-Instanz (aus `player_scene`) reingespawned wird
- In `world.tscn` gibt es ein `MultiplayerSpawner` Node, der benötigt ebenfalls in der `Autospawn-List` die `player_scene`

---
<br>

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
