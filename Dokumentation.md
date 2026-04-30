Das Spiel basiert auf der Godot Engine 4.6.2

# Multiplayer und Networking

Ansprechpartner – Lâm

Multiplayer und Networking funktioniert in unserem Spiel über [GodotSteam](https://godotsteam.com/), eine Extension die mehrere Skripts enthält, um direkt mit der [Steamworks SDK](https://partner.steamgames.com/doc/sdk) zu kommunizieren. **Steam** von Valve stellt mit der **Steamworks SDK** ein starkes Tool bereit, um in unserem Fall die Verbindung zwischen Spielenden auf eine _einfachere™_ Art und Weise umzusetzen (ohne viel Low-Level-Network-Knowledge).

Aktuell funktioniert Multiplayer mit einem LobbyID-System und läuft wie folgt ab:

> [!IMPORTANT]
> Zum Testen vom Multiplayer werden **2 Geräte** (mit neustem Projekt-Stand) mit jeweils **unterschiedlichen** Steam Accounts benötigt.

1. Beide müssen **Steam** auf ihrem Gerät gestartet haben (sonst kann nicht auf SteamworksSDK zugegriffen werden)
2. Beide starten das Spiel
3. P1 hostet ein Spiel und rrhält eine LobbyID (aktuell nur in der Godot Konsole zu sehen)
4. P2 joined dem Spiel in dem die LobbyID eingegeben wird
5. Wenn alles klappt sollten sich beide sehen und jeder kann jeweils einen Charakter bewegen
