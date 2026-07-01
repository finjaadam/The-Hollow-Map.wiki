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
5. Wenn alles klappt sollten sich beide in einer Lobby-UI befinden, wo
  - Liste an Spielenden angezeigt
  - "Bereit" gedrückt
  - Servername geändert
  - Start (wenn alle bereit sind **UND** mindestens 2 Spielende in der Lobby sind) gedrückt werden kann
6. Nach Start werden alle Spielende in die Welt teleportiert und jeweils einer Rolle (Spielende, Monster) zugeordnet

Aktuell ist jeder erstellte Server frei zugänglich.

---

# Charaktere

Es gibt zwei Rollen in unserem Spiel die jeweils zum Start des Spiels verteilt werden:
- das Monster, welches die Spielenden jagd
- die Spielenden, die versuchen vor dem Monster zu fliehen und gleichzeitig Schlüssel einsammeln müssen, um zu entkommen

Der Code wurde dafür wie folgt aufgebaut:

Die Oberklasse `General_Player` beinhaltet Funktionen und Elemente, die sowohl das Monster als auch die Spielenden benötigen
- Dazu gehörten unter anderem: (Kamera)-Bewegung, Proximity-Voice-Chat, Raytraced-Audio, ...
- ohne die Oberklasse müssten wir Änderungen stetig an zwei Stellen abändern, was wiederum zu Fehlern führen kann

>[!IMPORTANT]
> Alle notwenigen Variablen für die Oberklasse müssen bei der Monster und Player-Szene jeweils reingezogen werden (z.B. Camera3D, Footstep-Controller, CanvasLayer, ...)

Aus der Oberklasse `General_Player` erben die Sub-Klassen `Monster` und `Player`
  - Diese besitzen bereits die Funktion `on_ready` die bei der Oberklasse überschrieben wird (on_ready triggert, wenn _ready in der Oberklasse getriggert wird)
  - ansonsten können in den Sub-Klassen jeweils rollenspezifischer Code geschrieben werden


## Charaktere-Sync

Um Position und andere Werte zu syncen, nutzen wir den `MultiplayerSynchronizer` Node, der jeweils in Player und Monster verbaut ist. Wichtig: Um bestimmte Properties von Spielenden zu syncen (wie halt Rotation oder Position) muss das unten im Reiter "Replication" festgelegt werden.

> [!IMPORTANT]
> Wichtiges Learning: `MulitplayerSync` updated die Replication-Properties **ohne** Interpolation vom vorherigen Zustand. D.h. Remote-Spielende machen "Micro-Jumps" weil halt die Position dazwischen nicht interpoliert wird. Das kann behoben werden, indem eine extra Variable e.g. `network_position` immer nach einer Positionsänderung (durch `move_and_slide()`) durch `position` geupdated wird. Die `network_position` property wird statt der eigentlichen Position im MultiplayerSynchronizer gesynced. Anschließend müssen NUR remote player im `process` die aktuelle Position mit der neuen Network-Position mit `lerp()` interpolieren.

## Modell-Animationen

Animationen erfolgen über den `AnimationPlayer` in Kombination mit dem `AnimationTree` innerhalb des AnimationTrees gibt es einen Pfad zwischen `Idle` und `Walk` Animation, welche von der property `velocity`  beeinflusst wird. Ist also velocity == 0 --> Idle, bei velocity > 0 --> Walk

Wichtig zu erwähnen, dass bei neu hinzugefügten Animationen folgende Schritte gemacht werden sollten (doppelklick auf .fbx-Datei):
- beim Skeleton3D eine BoneMap mit SkeletonProfileHumanoid hinzufügen (Profile sollte alles grün sein, ansonten müssen die dazugehörigen Knochen noch ausgewählt werden)
- Animation selber (zB. `mixamo_com`) auf Loop stellen + als extra Datei sichern
- Reimport drücken

Anschließend kann nämlich in der animation_library eine neue AKTION hinzugefügt und die neu erstellte Animations-Datei direkt eingebettet werden.

Für mehr Info gerne [dieses Video](https://www.youtube.com/watch?v=Eo0QKDzJ4eo&t=406s) abchecken.

## Spielhinweis
Player erhalten bei Spielstart den Hinweis "Findet alle Schlüssel." bzw. "Finde einen Schluessel."
Wenn alle Schlüssel gefunden wurden, erhalten sie: "Findet gemeinsam einen Ausgang." bzw. "Finde einen Ausgang."

---

# Proximity Voice Chat

Ansprechpartner - Lâm

Auch in diesem Bereich rettet die GodotSteam-Library (durch SteamworksSDK) den Tag. Sie kümmert sich auch hier um das ganze Low-Level-Handling von Audio-Übertragung, wodurch nur noch das Handling von 3D Audio durch Godot gemacht werden muss.

Aktuell kann im `AudioController` Node folgende Variablen eingestellt werden:
- `voice_max_distance` = Beschreibt maximale Distanz zwischen 2 Playern, wo man sich noch hören kann (danach hört man absolut nichts mehr)
- `voice_unit_size` = Beschreibt wie schwach die Abnahme der Lautstärke bis zur `max_distance` ist. A.k.a. höher = man hört bis knapp zur max_distance andere lauter (glaube ich)

Für mehr Infos [die docs abchecken](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html).

Aktuell fehlt es noch an wichtigen Funktionen wie:
- Push-To-Talk
- Im Menü richtiges Mikro auswählen (aktuell kann das nur im Godot Editor gemacht werden)

---

# Raytraced Audio

Anspreachpartner – Lâm

Nachdem 3D Audio in Form des Proximity-VoiceChats hinzugefügt wurde, die abhängig von Distanz und Richtung die Lautstärke regulierte und so einen 3D-Audio-Effekt erstellt, wurde das ganze System um 🗣️ **RAYTRACED AUDIO** 🗣️ erweitert. Raytraced Audio ist eine Technik, die es erlaubt, Sounds abhängig von der Umgebung mit Echo und Dämpfung angepasst zu hören, indem Strahlen vom Zuhörer aus geschossen werden und Geräuschquellen abhängig von Abstand und Wänden anzupassen.

Das ganze geschieht über das [Raytraced-Audio Plugin](https://github.com/WhoStoleMyCoffee/raytraced-audio), die dann nur noch implementiert werden musste. Der eigene Player bekommt in seiner Weltszene seine "Ohren" (RaytracedAudioListener) und jeder andere Player (in der eigenen Instanz seines Spiels) bekommt die Lautsprecher wo die Rays des Listeners durchfliegen.

Innerhalb des RaytracedAudioPlayer3D im Audiocontroller können Einstellungen getroffen werden wie Mic-Lautstärke (VolumeDB) oder die maximale Distanz, ab dem man sich nicht mehr hört (max_distance) etc etc.

Innerhalb des RaytracedAudioListener (der erst bei runtime erstellt wird) kann dann sowas wie Echo-Stärke und Muffling-Stärke und andere Sachen eingestellt werden.

Es braucht nichts weiteres, um Raytraced Audio zu testen, einfach in eine Welt reinspringen und mit anderen ausprobieren ^^

---

# Infrastruktur und Menü

Ansprechpartner - Janek

Die Infrastruktur des digitalen Spiels versucht, eine Balance zwischen Simplizität und Verständlichkeit zu finden. Sie ist inspiriert vom [Godot Starter Kit by redflare](https://forum.godotengine.org/t/godot-4-4-1-starter-kit-full-project-structure-ready-to-play-menus/120423).

## Globale Funktionalitäten

Durch die AutoLoad-Funktionalität von Godot werden drei Skripte und deren Funktionen global bereitgestellt. Die Funktionalitäten werden im folgenden kurz erklärt.

- `SceneLoader.gd` stellt Funktionen bereit, die das wechseln zwischen Szenen verwalten. Dabei können Wartezeiten mit einem Ladebildschirm überbrückt werden.

> [!IMPORTANT]
> Jeder Szenenwechsel sollte mittels des SceneLoaders vorgenommen werden.

- `SaveData.gd` und `Settings.gd` ermöglichen es, von überall Daten session-übergreifend zu speichern. Die Daten werden in eine JSON-Datei gespeichert, und können nach bedarf gelesen und geschrieben werden. In die SaveData kommen Informationen zum Spieler wie der Anzeigename oder die Anzahl der gewonnenen Spiele. In die Einstellungen kommen ... die Einstellungen (Fullscreen, Lautstärke etc.). Zu finden sind die beiden Dateien im [`user://`-Verzeichnis](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html#accessing-persistent-user-data-user).

- Beim ersten Start des Spiels muss der Spieler einen Anzeigenamen zwischen 4 und 26 Zeichen angeben. Der Steam-Name wird als Vorschlag dafür eingefüllt.

## Einstellungen

Über die Einstellungs-Menüs können folgende Einstellungen persistiert werde:
- Audioeinstellungen für 4 verschiedene Busse: Master, Musik, Effekte und Voice-Chat
- Der Anzeigename des Spielers
- Videoeinstellungen: Vollbild, Fenster-Auflösung, VSync, Anzeigen des Ladebildschirms

## Pausebildschirm

Jeder Spieler kann im Spiel über `Esc` Einstellungen öffnen und anpassen. Das Spiel läuft dabei im Hintergrund weiter, der Spieler wird aber stummgestellt.

## Endbildschirm

Wenn die Spieler oder das Monster das Spiel gewinnen, werden alle Spieler auf Endbildschirme geschickt. Dafür muss nur die Funktion `end_game.rpc(playerVictory)` aufgerufen werden. Dabei bleiben alle mit dem Steam-Host verbunden, und können wählen ob sie wieder in die Lobby gehen wollen oder ins Hauptmenü verlassen wollen. Derweile können auch neue Spieler der Lobby beitreten.

---
# Monster

Ansprechpartner: Oliver

Das Monster steht aktuell in der Mitte der Karte, wo lediglich seine Idle-Animation abgespielt wird.

Das Monster soll ein spielbarer Charakter werden. In Vorbereitung darauf wurde eine CharacterBody3D-Node "Monster" in der Szene "map" erstellt. Dieser wurde die blob_monster.tscn, eine CollisionShape3D und ein AnimationTree untergeordnet.

## Animation
Im importierten Modell war bereits eine Animation vorhanden "mixamo_com". In den erweiterten Importeinstellungen des Modells wurde die Loop-Eigenschaft der Animation auf 'linear' gestellt.
Es wurde der Monster-Node eine AnimationTree-Node hinzugefügt. Diese steuert die Animation des Monsters. Desweiteren wurden in ihr die wesentlichen Eigenschaften zugewiesen:
- Anim Player = AnimationPlayer (des Monstes)
- Parameters > 'Playback' = AnimationNodeStateMachinePlayback
- Active = true
- Animation "mixamo_com" (Idle-Animation) im Tab 'AnimationTree' von der Node AnimationTree hinzugefügt und mit Start verbunden.

## Spielhinweis
Das Monster erhält bei Spielstart den Hinweis "Finde alle Menschen und vernichte sie."

---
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

Aktuelle Importeinstellung von modular-cave-final.glb:
- generate physics
- Body-Type: StaticBody3D
- Shape-Type: Trimesh

## Gestaltung der Karte

Es wurde mehrere Objekte von Sketchfab eingefügt. Diese sind:
- Zweige: https://skfb.ly/6FVsB
- Jukebox: https://skfb.ly/6xuMU
- Lagerfeuer: https://skfb.ly/6Vysv
Desweiteren...
- Mangroove Mushroom https://skfb.ly/ouCPo
- lowpoly roots: https://skfb.ly/6VtBI
- mangroove tree: https://skfb.ly/orI6p
- aaron-project: https://skfb.ly/6WWKH
- Rock_big: https://skfb.ly/6oARz
- Rock: https://skfb.ly/6nvFy
- Szlika / Rock: https://skfb.ly/R6Io
- Stone Group: https://skfb.ly/KBOI
Texturen:
- Woodzone-Boden: https://skfb.ly/pt6ur
- Sandzone-Boden: https://skfb.ly/pzUzW

Zweige liegen am Boden der Sound-Zonen, in denen Holzgeräusche gehört werden sollen. 

> [!IMPORTANT]
> Externe Assets im .gltf Format sollte in einem Ordner res/assets/[asset-name] (z.B. res/assets/camp_fire) gespeichert werden, damit deren meist gleichnamige scene.bin Dateien sich nicht gegenseitig überschreiben. Daraus würde ein missing-dependencies-Fehler resultieren, der erst nach einem Neuimport des .gltf-Objekts erkenntlich wird.

## Vorgehensweise der Gestaltung
Die Texturen der Karte werden in Blender dem Mesh zugewiesen. Dadruch entsetehen harte Kanten bzw. keine fließenden Übergänge von Texturen ineinander. An den Wänden der Höhle wird diese 'harte' Texturierung für den Spieler offensichtlich, was die Immersion hindern kann. Um dem entgegenzuwirken, wird die Naht zwischen unterschiedlichen Texturen mit weiteren 3D-Objekten wie beispielsweise Steinen verdeckt. Dadurch wirken die Regionen der Höhle natürlicher.

> [!IMPORTANT]
> Genutzte Assets zur Gestaltung der Karte sind ausschließlich freiverfügbare Assets von sketchfab.com. Bei der Auswahl der Assets wird bei 3D-Objekten auf ein möglichst undetailliertes Mesh mit wenigen Knoten geachtet. Außerdem dürfen alle verwendeten Assets - 3D-Objekte sowie Texturen - eine Dateigröße von 100MB nicht übersteigen, da dies den Upload von Dateien auf Github komplizierter machen würde.

## Ausgänge
Ansprechpartnerin - Finja

Es gibt mögliche Spawn-Points für die Ausgänge, von denen zwei ausgewählt werden.
Die Türen öffnen erst, wenn alle Spieler:innen in der Area vor einer gemeinsamen Tür stehen UND Anzahl gesammelter Schlüssel == Anzahl Spieler:innen im Team.Die Logik dazu findet sich in `ExitDoor.gd`.

---
# Schlüssel
Ansprechpartnerin - Finja

Schlüssel können aufgesammelt werden und werden dem Teaminventar hinzugefügt. Es können nur so viele Schlüssel aufgehoben werden, wie Spieler im Team vorhanden sind. Die Schlüssel können nicht wieder verloren werden.
Die Schlüsselanzahl wird nur den Spieler:innen angezeigt, nicht dem Monster.

---
# Teamleben/Sauerstoff
Ansprechpartnerin - Finja
Die Spieler:innen haben gemeinsame Leben in Form von Sauerstoff. Es gibt 50 Leben pro Spieler:in.
Der Sauerstoff wird mit der Zeit weniger.
Wenn Sauerstoff abgezogen wird, wird getestet ob dieser <= 0 ist --> wenn ja gewinnt das Monster.
Die Teamleben werden nur den Spieler:innen angezeigt, nicht dem Monster. Es wird als Progressbar angezeigt (ohne Text). Ästethischer und am Ende Nervenkitzel, wie viele Leben es denn noch etwa sind.

---
# Minispiel Items
Ansprechpartnerin - Finja
Die Minispiel-Items sind Angeln, Steinäxte und Runen.
Auf der Karte spawnen pseudo zufällig (mögliche Spawnpoints festgelegt) die Items.
Es gibt 3 verschiedene Runentypen (cosmic, nature, water). Diese haben unterschiedliches Aussehen. Von jedem Runentyp werden jeweils zwei Runen gespawned (also insgesamt 6 Runen).
Die restlichen gespawnten Items des gleichen Typs verschwinden von der Map, sobald ein Item des Typs aufgehoben wurde (Spielerin hebt Angel auf --> alle anderen Angeln auf der Map verschwinden). Funktioniert auch mit den jeweiligen Runentypen. 

Items die aufgenommen wurden, werden im Inventar gespeichert. Statt des schwarz weißen "Slots" in der UI, wird ein buntes Bild vom Item angezeigt, wenn das Item aufgehoben wurde.

Das Angelminispiel kann nur gestartet werden, wenn die Angel im Inventar liegt, z. B.

## Spitzhacken Minispiel
Ansprechpartner - Aaron

Für dieses Minispiel muss im ersten Schritt eine Spitzhacke auf der Karte aufgesammelt werden. Im zweiten Schritt muss der Stein zum dazugehörigen Minispiel gefunden werden, um einen Schlüssel zu erhalten. Der Spieler kann das Minispiel per Taste E auf den Stein starten.
Dabei erscheint ein Fenster mit einem Steinfeld auf der linken Seite und einer Powerbar auf der rechten Seite.
Mit der linken Maustaste kann die Kraft pro Schlag aufgeladen werden. Bei geringer Aufladung werden nur wenige Steine im Steinfeld zerstört. Bei großer Aufladung werden mehrere Steine zerstört.
Ein Schlüssel ist unter einem der Steine zufällig versteckt.
Das Minispiel ist zwei Mal auf der Karte platziert.

### Assets

Die verwendeten Assets sind hier zu finden:

* [Spitzhacken-Sound](https://opengameart.org/content/mining-pick)
* [Stein-Textur](https://opengameart.org/content/stone-blocks)
* [Powerbar](https://bdragon1727.itch.io/basic-pixel-health-bar-and-scroll-bar)
* [Mousecursor](https://kenney-assets.itch.io/cursor-pack)

## Angel Minispiel

Zuerst muss im Höhlensystem eine Angel gefunden und aufgesammelt werden. Danach kann mit einer in der Höhle platzierten Felsspalte per Taste "E" interagiert werden, was das Spielfenster öffnet. Es wird eine schwarz-weiß Felsspalte dargestellt, wobei oben eine Angel platziert ist. Der Maus-Cursor fungiert als Angelhaken und kann bewegt werden. Am Boden der Felsspalte befindet sich ein Schlüssel, der hochgeangelt werden soll. Man bewegt also die Maus zum Schlüssel, aber muss dabei vorsichtig agieren. Wenn man mit dem Haken eine Felswand berührt, wird in der Spielwelt ein Ton abgespielt, das dem Monster verraten kann, wo man sich grade befindet. Am Ende des Spiels ist der Schlüssel eingesammelt und es schließt sich automatisch. Die Höhlenspalte verschwindet ebenso.
Das Minispiel ist zwei Mal auf der Karte platziert.

## Runen Minispiel
Ansprechpartner - Janek und Finja

Das Minispiel wird freigeschalten, wenn das Team alle 3 Runen-Typen auf der Map gesammelt hat. Danach kann man mit dem Obelisken interagieren, und es öffnet sich das Minispiel. Dort sieht man 3x3 Felder, in denen zufällig eine entsättigte und transparente Variante der drei Runen erscheint. Man muss sich merken, welche Rune in welches Feld kommen soll, und von rechts dann die Runen in die richtigen Felder ziehen. Macht man einen Fehler ertönt ein lautes Geräusch, und das Spiel setzt sich zurück. Schafft man es erhält man einen Schlüssel und das Spiel wird geschlossen und verschwindet von der Map.
Das Minispiel ist zwei Mal auf der Map platziert.

### Assets
Ansprechpartnerin - Sandra

Die 3D-Modelle für die Runen Assets von Sketchfab sind zu finden unter:
* [Low Poly Fantasy Rune Stone](https://sketchfab.com/3d-models/low-poly-fantasy-rune-stone-b78539a01fce41fea5d4ad1d1afd7b83)
* [Nature Rune - Runescape](https://sketchfab.com/3d-models/nature-rune-runescape-faa7319f30df41a5ab6bc4396afa250f)
* [Water Rune - Runescape](https://sketchfab.com/3d-models/water-rune-runescape-b62ec069ec2d476db1cdd41393dc301c)
* [Cosmic Rune - Runescape](https://sketchfab.com/3d-models/cosmic-rune-runescape-50aae099105343619c430e6a46d3ae1d)

---

# Taschenlampe
Der Spieler kann per Taste F eine Taschenlampe für 5 Sekunden aktivieren, die Licht spendet. Andere Spieler und das Monster können dies aber ebenso wahrnehmen. Nach der Verwendung der Taschenlampe kommt es zu einer Cooldown-Zeit von 30 Sekunden, in der der Spieler die Taschenlampe nicht verwenden kann. Wenn das entsprechende Icon wieder sichtbar ist am unteren Bidlschirmrand, kann das Feature wieder aktiviert werden.

---

# Monster-Fähigkeiten
Das Monster hat 3 Fähigkeiten, die jeweils nach Aktivierung eine bestimmte Cooldown-Zeit besitzen. Aktuell kann das Monster:
- Sprinten (Erhöhte Laufgeschwindigkeit)
- Riechen (Kann für einen kurzen Moment alle Spielenden durch die Wand sehen)
- Fallen legen (wenn Spielende reinlaufen, bleiben sie für einige Zeit eingefroren stehen, Spielende können aber auch in die Nähe der Falle und diese entschärfen)

Das ganze Fähigkeiten-System wird gemanged durch den `AbilitySystem` Node im Monster.tscn. Bei neuen Fähigkeiten muss das Skript `MonsterAbility` erweitert werden und an ein neues MonsterAbility-Objekt.tres angehangen werden. Anschließend kann die Fähigkeit in die List des Ability-Systems implementiert werden.

# Monster-Aura
Das Monster besitzt eine Aura rund um sich herum. Sobald Spielende zu nahe kommen, bekommen sie eine feste Anzahl an Schaden / Leben abgezogen pro Zeitabstand.

---
# Sounddesign

## Schritte
Ansprechpartner - Emma

Für die Wiedergabe von Schrittgeräuschen gibt es drei Skripte:
1. `AreaSoundManager.gd` – Wird als SoundManager global (AutoLoad) bereitgestellt und durchsucht beim Start den angegebenen Ordner zu den Footstep-Sounds nach Unterordnern. Jeder Unterordner entspricht einem Oberflächentyp (STONE, GRAVEL, WATER, WOOD, SAND) und muss alle .mp3-Dateien enthalten, die für diese Oberfläche abgespielt werden sollen. Das Skript stellt die Funktion `get_footstep(surface: SurfaceType)` bereit, die zufällig einen Sound aus dem passenden Ordner auswählt.

2. `MapArea.gd` – Wird auf eine Area3D in der Map angewendet und legt über eine Variable den _surface_type_ fest, welcher als Oberflächentyp in dieser Region gilt. Beim Start registriert sich die Region in der Gruppe _footstep_region_, damit sie vom `FootstepController.gd` erkannt wird.

3. `FootstepController.gd` – Hängt am Player (Node3D) und erzeugt automatisch einen kugelförmigen Area3D-Detektor unterhalb des Spielers. Sobald der Detektor eine FootstepRegion überlappt, wechselt der Controller auf deren Oberflächentyp. Die Methode `tick(on_floor, is_moving, delta)` wird vom Player-Skript aufgerufen und spielt einen zufälligen Schritt-Sound der aktuellen Oberfläche ab. Verlässt der Spieler eine Region, wird auf die letzte bekannte Region zurückgegriffen, andernfalls auf STONE als Standard.
In diesem Skript kann außerdem über drei Variablen Einstellungen getätigt werden:
- `footstep_interval` – Wartezeit in Sekunden zwischen zwei Schrittgeräuschen
- `detector_radius` – Reichweite der unsichtbaren Kugel, die nach Fußboden-Regionen sucht
- `detector_offset` – Position dieser Kugel relativ zum Spieler

### Sounds
Die verwendeten Sounddateien sind auf pixabay.com zu finden unter:
1. Sand-Zone:
- https://www.sfxlibrary.com/sound/21/footstep+on+sand+1/
- https://www.sfxlibrary.com/sound/22/footstep+on+sand+2/
- https://www.sfxlibrary.com/sound/23/footstep+on+sand+3/
- https://www.sfxlibrary.com/sound/24/footstep+on+sand+4/
2. Kies-Zone:
- https://pixabay.com/sound-effects/film-special-effects-gravelfootstep001-100259/
- https://pixabay.com/sound-effects/film-special-effects-gravelfootstep002-100261/
- https://pixabay.com/sound-effects/film-special-effects-gravelfootstep003-47147/
3. Holz-Zone:
- https://pixabay.com/sound-effects/film-special-effects-steps-on-undergrowth-31318/
4. Wasser-Zone:
- https://pixabay.com/sound-effects/nature-puddle-light-footsteps-505028/
5. Stein-Zone:
- https://pixabay.com/sound-effects/film-special-effects-footsteps-stone-68257/


## Monster Proximity (Verfolgung)
Ansprechpartner - Emma

Der `MonsterProximityController.gd` überwacht die Distanz des Spielers zum Monster. Sobald das Monster in den 15‑Meter‑Radius eintritt, werden Herzschlag‑ und Chase‑Music geloopt abgespielt und beim Verlassen nach 5 Sekunden wieder gestoppt. Zusätzlich brüllt das Monster in zufälligen Abständen zwischen 3 und 10 Sekunden, solange es in Reichweite ist. Der Jumpscare-Sound wird nur ausgelöst, wenn alle drei Bedingungen erfüllt sind: Das Monster ist maximal 5 Meter entfernt, der Jumpscare wurde bei dieser Annäherung noch nicht abgespielt, und der Spieler hat tatsächlich Sichtkontakt – dafür wird sowohl die Blickrichtung der Kamera als auch geprüft, dass keine Wand dazwischen ist. Das ganze Proximity‑System läuft nur für den lokalen Spieler und nutzt RaytracedAudioPlayer3D für positionsbasiertes Audio.

### Sounds
Die verwendeten Sounddateien sind auf pixabay.com zu finden unter:
- https://pixabay.com/sound-effects/horror-jumpscare-v3-335600/
- https://pixabay.com/sound-effects/musical-sfx-custom-version-of-jaws-theme-cinematic-sound-effect-461780/
- https://pixabay.com/sound-effects/people-heartbeat-87754/

## Menü
Ansprechpartner - Emma

Für die Wiedergabe von Hintergrund-Musik und Button-Sounds im Menü gibt es ein neues Skript:

**MenuSoundManager.gd** – Wird als globaler SoundManager (AutoLoad) bereitgestellt und initialisiert drei Audio-Player (Musik, Ambient, Soundeffekte). Der Manager verbindet sich mit dem `scene_loading_finished`-Signal des `SceneLoader`, um bei jedem Szenenwechsel automatisch zu prüfen, ob die aktuelle Szene in der Gruppe `main_menu` ist. Ist das der Fall, werden Menü-Musik und Ambient-Timer gestartet – andernfalls gestoppt. Der Ambient-Timer spielt in zufälligen Abständen (5–20 Sekunden) eine der .mp3-Dateien aus `res://audio/music/menu/ambient/` ab. Die Funktion `connect_button_sounds(root)` wird für jede Szene aufgerufen und durchsucht rekursiv alle Button-Nodes (inkl. CheckBox, OptionButton) nach `pressed`- bzw. `item_selected`-Signalen und verbindet sie mit dem Klick-Sound.

_Zusätzlich ist es wichtig zu wissen, dass ..._
- **PauseMenu.gd** – Das PauseMenu wird nicht über den SceneLoader, sondern dynamisch erzeugt und als Kind des aktuellen Szenenbaums eingefügt. Daher feuert das `scene_loading_finished`-Signal hier nicht. Stattdessen ruft das PauseMenu in `_ready()` selbst `MenuSoundManager.connect_button_sounds(self)` auf, um seine Buttons mit Sounds zu verbinden.

- Die **Hauptmenü-Szenen** fügen sich in `_ready()` mit `add_to_group("main_menu")` zur gleichnamigen Gruppe hinzu. Szenen außerhalb dieser Gruppe lösen keine Menü-Hintergrund-Musik aus.

### Sounds
Die verwendeten Sounddateien sind auf pixabay.com zu finden unter:
- https://pixabay.com/sound-effects/nature-sound-of-a-drop-of-water-131023/
- https://pixabay.com/sound-effects/film-special-effects-caveatmosphere-72636/
- https://pixabay.com/sound-effects/film-special-effects-cave-taps-89098/
- https://pixabay.com/sound-effects/soft-wind-477404/
- https://pixabay.com/sound-effects/people-heartbeat-87754/

## Sounds für Assets & Atmosphäre
Ansprechpartner - Emma

### Assets:
- Lagerfeuer: In der Nähe ist ein entsprechendes Knistern der Glut/des Lagerfeuers zu hören.
- Jukebox: Beim Berühren der Jukebox wird kurz ein von drei Sounds zufällig abgespielt. Dadurch können andere auf den Spieler aufmerksam werden.

### Sounds
Die verwendeten Sounddateien sind auf pixabay.com zu finden unter:
1. Lagerfeuer: 
- https://pixabay.com/sound-effects/film-special-effects-fireplace-sound-1-199846/
2. Jukebox: 
- https://pixabay.com/sound-effects/musical-intro-music-black-box-brand-jingle-13222/
- https://pixabay.com/sound-effects/musical-intro-music-black-box-edm-sound-effect-12213/
3. Exit Door:
- https://pixabay.com/sound-effects/film-special-effects-fairy-sound-6469/

### Atmosphäre:
Im ``AreaSoundManager.gd`` wird beim Start ein default RaytracedAudioPlayer3D generiert, der als Basis-Atmomsphäre konstant einen Sound abspielt. Dieser ist speziell für alle default Zonen (Stein) ausgelegt. Sobald der Spieler eine spezifische Sound-Region betritt (z. B. Wasser- oder Waldgebiet), wird ein Tween gestartet, das das Default-Ambient innerhalb von 3 Sekunden auf -80 dB herunterblendet. Dadurch entsteht akustischer Platz für die eigenen Klänge dieser Zone (etwa plätscherndes Wasser oder Wind). Verlässt der Spieler die Zone, wird die Lautstärke über ebenfalls 3 Sekunden wieder auf -20 dB hoch gefahren, sodass die Basis-Atmosphäre zurückkehrt.

Jede ``MapArea.gd`` ist eine spezifische Sound-Zone auf der Karte und erzeugt beim Betreten ihre eigene Ambient-Atmosphäre. Dazu iteriert sie über ein Array von Sounds und legt für jeden Eintrag einen eigenen RaytracedAudioPlayer3D in der Zonenmitte (default) an. Jeder Player übernimmt die exportierten Einstellungen für Lautstärke, Tonhöhe, Reichweite und Position.

### Sounds
Die verwendeten Sounddateien sind auf pixabay.com zu finden unter:
1. Sandzone:
- https://pixabay.com/sound-effects/film-special-effects-stick-scratching-sand-92827/
- https://pixabay.com/sound-effects/film-special-effects-pouring-sand-onto-sand-8-seconds-291368/
2. Kies-Zone:
- https://pixabay.com/sound-effects/film-special-effects-gravel-stone-dirt-debris-falling-small-1-3-36216/
3. Holz-Zone:
- https://pixabay.com/sound-effects/film-special-effects-wood-creak-72307/
4. Wasser-Zone:
- https://pixabay.com/sound-effects/nature-droplets-in-a-cave-482871/
5. Stein-Zone: 
- https://pixabay.com/sound-effects/film-special-effects-stone-creek-43557/

# Menu Design

Ansprechpartner - Sandra 

Für das Anpassen des Menu Design wird ein Project Theme verwendet.

## Project Theme 

Unter `Projekt>Projekteinstellungen>GUI>Theme>Benutzerdefiniert` wird die `theme.tres` zu finden unter `The-Hollow-Map/ui/theme.tres` als Project Theme festgelegt. 

Mit Klick auf die `theme.tres` können die einzelnen Elemente (`Buttons`, `Label`,…) angepasst werden. Anschließend überschreibt es das Design für alle gleichen Elemente.

Aktuell wurden die **Schriftart** und **Schriftgröße** von den Elementen `Button`, `Label`, `LineEdit`, `OptionButton` und `RichtTextLabel` verändert. Weitere Elemente können über das `+` hinzugefügt und angepasst werden.

## Fonts 

Die Fonts sind im Ordner `The-Hollow-Map\ui\screens\menu\fonts` zu finden. Für Buttons und Label wird `Kust` verwendet. Für normalen Text `NotoSans`. Der Text kann im Project Theme `theme.tres` den Elementen zugewiesen werden. 

## Theme Overrides

Das Theme kann für einzelne Elemente auch überschrieben werden. Dafür wird das Element ausgewählt und rechts im **Inspector** unter **Theme Overides** verändert. 
Aktuell betrifft das die Label für die Prozentanzeige in den Audio-Einstellungen.

# Brettspiel

Die Anleitung des zugehörigen Brettspiels für das Spiel ist im Ordner `board game instructions` zu finden.

