# Centered Loading Bar

A small Fabric mod for Minecraft 26.4 that cleans up the loading screen: the Mojang Studios logo
is gone and the loading bar sits in the middle of the screen, where the logo used to be, instead
of alone near the bottom. It only changes how the loading screen looks — nothing in the game
itself.

*[Po polsku niżej.](#user-content-po-polsku)*

<p><img src="src/main/resources/assets/centered-loading-bar/icon.png" width="160" alt="Centered Loading Bar icon"></p>

![Vanilla loading screen next to Centered Loading Bar](screenshots/comparison.png)

Tested on a MacBook Air M1 with Minecraft 26.3 and Fabric Loader 0.19.5, October 2026; the
screenshots above are taken in the game.

## Install

1. Have a Minecraft 26.4 profile with [Fabric Loader](https://fabricmc.net/use/) — in the
   Modrinth App or Prism Launcher, just pick Fabric when creating the profile.
2. Download the `.jar` from [Releases](https://github.com/EnderNoch/Centered-Loading-Bar/releases/latest) and put it in
   the profile's `mods` folder.
3. Start the game. There is nothing to set up.

## Good to know

- **Fabric API is not needed.** The mod uses only Fabric Loader, so it adds nothing else to the
  profile.
- **It works on every loading screen** — when the game starts and when resources reload (changing
  resource packs, F3+T).
- **The Monochrome Logo option works too.** With Accessibility → Monochrome Logo on, the screen is
  black instead of red; the logo is still hidden and the bar still centred.
- **It gets along with [Reimagined Intro](https://modrinth.com/mod/reimagined-intro).** Both can be
  installed at once.
- **Client-side only.** Servers don't need it and don't notice it.
- **A future Minecraft update won't crash the game because of it.** If Mojang changes the loading
  screen, the mod simply stops doing anything until it's updated.

## Building

Gradle needs a JDK 17 or newer to start and downloads JDK 25 for the build by itself:

```
./gradlew build
```

The mod ends up in `build/libs/`.

## Publishing to Modrinth

Bump `version` in `gradle.properties`, then:

```
CHANGELOG="what changed" ./gradlew build modrinth
```

The token is read from `MODRINTH_TOKEN`, or else from `~/.config/modrinth/token`; it needs the
Create versions, Read versions and Write versions scopes. After the upload the version is marked
client-only by itself. Add `-PmodrinthDebug` to see what would be uploaded without uploading it.

## License

MIT, see [LICENSE](LICENSE).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

---

## Po polsku

*[In English above.](#user-content-centered-loading-bar)*

Mały mod Fabric do Minecrafta 26.4, który porządkuje ekran ładowania: logo Mojang Studios znika,
a pasek ładowania stoi na środku ekranu, tam gdzie było logo, zamiast samotnie przy dolnej
krawędzi. Zmienia tylko wygląd ekranu ładowania, nic w samej grze.

<p><img src="src/main/resources/assets/centered-loading-bar/icon.png" width="160" alt="Ikona Centered Loading Bar"></p>

![Ekran ładowania vanilli obok Centered Loading Bar](screenshots/comparison.png)

Sprawdzony na MacBooku Air M1 z Minecraftem 26.3 i Fabric Loaderem 0.19.5, październik 2026;
zrzuty wyżej są zrobione w grze.

### Instalacja

1. Przygotuj profil Minecraft 26.4 z [Fabric Loaderem](https://fabricmc.net/use/): w Modrinth App
   albo Prism Launcherze wystarczy wybrać Fabric przy tworzeniu profilu.
2. Pobierz plik `.jar` z [Releases](https://github.com/EnderNoch/Centered-Loading-Bar/releases/latest)
   i wrzuć go do folderu `mods` profilu.
3. Uruchom grę. Niczego nie trzeba ustawiać.

### Dobrze wiedzieć

- **Fabric API nie jest potrzebne.** Mod używa tylko Fabric Loadera, więc nie dokłada do profilu
  nic więcej.
- **Działa na każdym ekranie ładowania**: przy starcie gry i przy przeładowaniu zasobów (zmiana
  paczek zasobów, F3+T).
- **Opcja Monochromatyczne logo też działa.** Gdy w Ułatwieniach dostępu jest włączone
  Monochromatyczne logo, ekran jest czarny zamiast czerwonego; logo dalej jest schowane, a pasek
  dalej na środku.
- **Dogaduje się z [Reimagined Intro](https://modrinth.com/mod/reimagined-intro).** Oba mogą być
  zainstalowane naraz.
- **Tylko po stronie klienta.** Serwery go nie potrzebują i go nie zauważają.
- **Przyszła aktualizacja Minecrafta nie wysypie przez niego gry.** Jeśli Mojang zmieni ekran
  ładowania, mod po prostu przestanie cokolwiek robić, dopóki nie dostanie aktualizacji.

### Budowanie

Gradle potrzebuje do startu JDK 17 albo nowszego, a JDK 25 do budowania pobiera sam:

```
./gradlew build
```

Mod ląduje w `build/libs/`.

### Wysyłanie na Modrinth

Podbij `version` w `gradle.properties`, potem:

```
CHANGELOG="co się zmieniło" ./gradlew build modrinth
```

Token jest czytany z `MODRINTH_TOKEN`, a jeśli go nie ma, z `~/.config/modrinth/token`; potrzebuje
uprawnień Create versions, Read versions i Write versions. Po wysłaniu wersja sama dostaje oznaczenie
„tylko klient”. Dodaj `-PmodrinthDebug`, żeby zobaczyć, co zostałoby wysłane, bez wysyłania.

### Licencja

MIT, zobacz [LICENSE](LICENSE).

To nie jest oficjalny produkt Minecraft. Nie jest zatwierdzony przez Mojang ani Microsoft ani z
nimi powiązany.
