<p align="center"><img src="images/icon.png" width="96" alt=""></p>

<h1 align="center">DK2 Skirmish Map Generator</h1>

<p align="center">
Endless new skirmish maps for <b>Dungeon Keeper 2</b> – with heroes to fight on top of the other keepers.<br>
<b>Beta</b> · Windows · English / Polski
</p>

<p align="center"><img src="images/screenshot.png" alt="DK2 Skirmish Map Generator"></p>

**🇬🇧 English** · [🇵🇱 Polski](#-polski)

## What is it?

A small Windows app that generates random skirmish maps for Dungeon Keeper 2 and saves them straight into your game. It is made to pair with the **[Advanced AI Overhaul (AAO)](https://github.com/GeroyAnekdotov/DK2-Advanced-AI-Overhaul)** mod by GeroyAnekdotov: you play against tougher AI keepers, and on top of that every keeper also has to fight the heroes. It works like a PvE mode with a bit of a roguelike feel: each map is different, and the waves never stop.

- **2–5 keepers** (pink included), map sizes 80×80 to 128×128
- **Terrain types:** mixed, open caves, lakes and islands, lava lakes, rock corridors. Lakes and lava maps get winding rivers with fords, and the map edge is natural and uneven
- **Hero outposts and forts** around the map, plus a **central citadel** with guard rooms, traps and a prize (gold, mana, gems or a prisoner to capture)
- **Hero gates** that send waves at the keepers: from the centre (the target order changes every time you start the map) or one gate per keeper, destructible or not
- The last planned wave brings the **Lord of the Land**, then come **endless waves**
- **Fair for everyone:** every keeper gets exactly the same base area, resources, forts and distances
- **Presets** (Clean / Citadel / Siege) for a quick game, **advanced options** if you like to tinker
- Every map has a visual summary: key numbers with game icons, a **wave timeline** and the hero parties, and it updates live as you change options

## Requirements

- Dungeon Keeper 2 (Steam or GOG), on Windows 10/11
- Recommended: the **Flame** mod loader with the **[AAO](https://github.com/GeroyAnekdotov/DK2-Advanced-AI-Overhaul)** AI mod. That's the setup the generator is tested and balanced on (AAO on Normal and Hard).
- Without AAO, pick **Opponents → Original game AI** in the app. It switches to a much easier set, otherwise the heroes are too strong for the vanilla bots. *This set isn't fully tested in game yet, so feedback is welcome.*

The app doesn't change any game or mod files. It only adds new map files to the game's maps folder. It uses the graphics from your own DK2 install for its look, and no game files are included.

## Install

1. Download the latest `GeneratorMapDK2.zip` from **[Releases](../../releases)**.
2. Unpack it into a new folder inside **the game folder you play from**, for example:
   `...\Steam\steamapps\common\Dungeon Keeper 2\MapGenerator\`
   **Using Flame Mod Manager?** It keeps a separate copy of the game. Use the folder it shows as *Game folder*, e.g. `...\Dungeon Keeper 2 - Flame ModLoader\MapGenerator\`. The generator is a separate app, not a Flame mod, so **don't** add it with *Install Mod…*.
   You should then have `GeneratorMapDK2.exe` and the `_internal` folder next to each other. Keep them together, because the exe doesn't run without `_internal`.
3. Run `GeneratorMapDK2.exe`. Check the **Game:** line at the top: maps are saved into that copy of the game. If it's not the one you play from, click **Change game folder…**.

**"Windows protected your PC"?** That blue SmartScreen window shows up because the app isn't signed with a paid certificate. Click **More info → Run anyway**. The app doesn't need admin rights, doesn't connect to the internet and doesn't install anything.

## How to use

1. Pick a **map type**, your **opponents** (AAO or original AI), the number of keepers and the map size.
2. Click **Generate map**. You'll see a preview and a summary with a wave timeline. Change any option and the map updates live (same seed). Click **Generate map** again for a brand new one.
3. Like it? Click **Save to game**. The map appears in the game's skirmish map list under the name you gave it (or an automatic one).
4. **My generated maps…** lists everything you saved and lets you delete maps you don't need anymore.

The same **seed** always gives the same map, so you can share a seed with friends.

## Feedback

Found a bug, or are the waves too strong or too weak? Post on Discord or open an **[Issue](../../issues)**, and please add the map details:

1. Click **Copy for bug report** next to the map summary. For a map you saved earlier, use **My generated maps…**, select it and click the same button.
2. Paste it (Ctrl+V) into your message.

This copies the app version, seed, all settings and the summary, so the exact same map can be recreated and checked.

## License

Free to download and play. **All rights reserved**: please don't redistribute, sell or modify the app. Dungeon Keeper 2 is a trademark of its respective owners. This is a fan project and isn't affiliated with them.

---

## 🇵🇱 Polski

**Co to jest?** Aplikacja na Windows, która generuje losowe mapy do trybu potyczki w Dungeon Keeper 2 i zapisuje je od razu w grze. Powstała do grania z modem **[AAO](https://github.com/GeroyAnekdotov/DK2-Advanced-AI-Overhaul)** (GeroyAnekdotov): walczysz z mocniejszymi strażnikami AI, a do tego wszyscy muszą odpierać bohaterów. Działa to jak tryb PvE z nutą roguelike: każda mapa jest inna, a fale nigdy się nie kończą.

**Co ma:**
- 2–5 strażników (z różowym);
- różne tereny;
- posterunki i forty bohaterów;
- cytadelę w środku z pułapkami i nagrodą;
- bramy bohaterów z falami, Władcę Krainy i fale bez końca;
- równe warunki dla każdego strażnika;
- gotowe presety i opcje zaawansowane.

**Wymagania:**
- Dungeon Keeper 2 na Windows 10/11.
- Zalecane: Flame z modem [AAO](https://github.com/GeroyAnekdotov/DK2-Advanced-AI-Overhaul), bo na tym zestawie wszystko jest sprawdzone (AAO Normal i Hard).
- Bez AAO wybierz w aplikacji **Przeciwnicy → Oryginalne AI gry**. To łatwiejszy zestaw, jeszcze w testach.
- Aplikacja nie zmienia plików gry ani modów, tylko dodaje mapy. Grafiki bierze z Twojej instalacji gry.

**Instalacja:**
1. Pobierz `GeneratorMapDK2.zip` z **[Releases](../../releases)**.
2. Rozpakuj go do nowego folderu w folderze gry, z którego grasz, np. `Dungeon Keeper 2\MapGenerator\`. Jeśli używasz **Flame Mod Managera**, to jest jego osobna kopia gry, np. `Dungeon Keeper 2 - Flame ModLoader\MapGenerator\`. Generator to osobny program, nie mod Flame, więc nie dodawaj go przez *Install Mod…*. `GeneratorMapDK2.exe` i folder `_internal` muszą leżeć razem.
3. Uruchom `GeneratorMapDK2.exe`. Jeśli pojawi się niebieskie okno „System Windows ochronił ten komputer”, kliknij **Więcej informacji → Uruchom mimo to**. Aplikacja nie ma płatnego podpisu, ale nie potrzebuje praw administratora i nie łączy się z internetem.

**Zgłaszanie błędów:** kliknij **Kopiuj do zgłoszenia błędu** obok podsumowania mapy (dla zapisanej wcześniej mapy: **Moje wygenerowane mapy…** → zaznacz → ten sam przycisk) i wklej wynik w wiadomości na Discordzie albo w zgłoszeniu na GitHubie.

**Licencja:** pobieranie i granie za darmo. Wszelkie prawa zastrzeżone: nie rozpowszechniaj, nie sprzedawaj i nie przerabiaj aplikacji.
