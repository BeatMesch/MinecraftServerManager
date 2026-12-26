<h1 align="center">Minecraft Server Manager</h1>

<p align="center">
  <b>Darmowy menedżer serwera Minecraft w Pythonie.</b><br>
  Instalacja serwera jednym kreatorem, konsola, gracze, pluginy i mody z Modrinth,<br>
  backupy i automatyzacja — wszystko w jednej ciemnej aplikacji.
</p>

<p align="center">
  <a href="https://github.com/BeatMesch/MinecraftServerManager/releases/download/v1.0/app.py"><b>⬇️ Pobierz Minecraft Server Manager (wersja 1.0)</b></a>
  ·
  <a href="https://github.com/BeatMesch/MinecraftServerManager/releases">Wszystkie wydania</a>
</p>

<p align="center">
  <img src="screenshots/screenshot-home.png" alt="Pulpit Minecraft Server Manager" width="800">
</p>

---

## ✨ Co potrafi

**🧙 Kreator instalacji**
Przy pierwszym uruchomieniu kreator prowadzi krok po kroku: folder serwera, typ serwera, wersja Minecrafta i ustawienia. Obsługiwane typy: **Vanilla, Paper, Spigot / Bukkit, Purpur, Fabric, Quilt, Forge i NeoForge** — pliki pobierają się automatycznie z oficjalnych źródeł (Mojang, Fabric, Paper i inne), a Spigot buduje się lokalnie przez BuildTools. Jest też samouczek pokazywany raz po instalacji.

**🏠 Pulpit**
Status serwera, gracze online, czas działania, obciążenie RAM i CPU z wykresem, przyciski **Start / Stop / Restart**, adres dla znajomych do skopiowania, ostatnia aktywność i zaplanowane zadania.

**🖧 Wiele serwerów**
Do **5 profili serwerów** w jednej aplikacji — przełączanie między serwerami, dodawanie nowych i usuwanie starych, każdy z własnym folderem, typem i wersją.

**🖥 Konsola Serwera**
Logi na żywo z filtrowaniem i wyszukiwaniem, wpisywanie komend z uzupełnianiem, szybkie komendy i automatyczna naprawa typowych błędów z konsoli.

**👥 Gracze**
Lista graczy online, whitelista, operatorzy, bany, czat serwerowy i szybkie akcje na graczach.

**⚡ Szybkie Akcje**
Gotowe akcje administracyjne jednym kliknięciem, zadania cykliczne (komunikaty, zapisy, restarty), powitanie graczy, tryb konserwacji i odliczanie do restartu.

**💾 Backupy**
Kopie zapasowe świata ręcznie i automatycznie, przywracanie, raporty, dodatkowa kopia w innym miejscu i pilnowanie wolnego miejsca na dysku.

**🧩 Pluginy i mody**
Lista zainstalowanych dodatków z włączaniem, wyłączaniem i usuwaniem oraz wbudowana wyszukiwarka **Modrinth** (opcjonalnie także CurseForge z własnym kluczem API) — dodatki dobierane do wersji serwera, pobierane razem z wymaganymi zależnościami. Samo-naprawa wykrywa niekompatybilne mody i wymienia je na zgodne wersje.

**🔄 Wersja serwera**
Zmiana wersji Minecrafta z kopią zapasową przed zmianą i automatycznym dopasowaniem modów/pluginów do nowej wersji.

**📝 Edytor server.properties**
Ustawienia serwera edytowane w formularzu, bez ręcznego grzebania w pliku.

**⚙ Ustawienia i Pliki**
RAM i flagi JVM, ścieżka Javy, automatyzacja (auto-restart, auto-zapis, auto-backup, restart o wybranej godzinie, zatrzymanie przy braku graczy), automatyczne otwieranie portu przez **UPnP** oraz tunel **Playit.gg**, gdy router nie ma UPnP — serwer dostępny dla znajomych bez przekierowania portów.

<p align="center">
  <img src="screenshots/screenshot-plugins.png" alt="Zakładka Pluginy" width="800">
</p>

<p align="center">
  <img src="screenshots/screenshot-backups.png" alt="Zakładka Backupy" width="800">
</p>

---

## 📥 Instalacja

Wymagania: **Windows**, **Python 3.10+** (z tkinterem — na Windows jest w standardowej instalacji z [python.org](https://www.python.org/downloads/)) oraz **Java** odpowiednia dla wybranej wersji Minecrafta.

1. Pobierz `app.py` ze [strony wydań](https://github.com/BeatMesch/MinecraftServerManager/releases).
2. Uruchom:

```bash
python app.py
```

Aplikacja używa tylko biblioteki standardowej Pythona — nie trzeba nic doinstalowywać. Jedyny opcjonalny dodatek to `miniupnpc` do automatycznego otwierania portów (UPnP); program potrafi zainstalować go sam, gdy będzie potrzebny.

Konfiguracja zapisuje się w folderze `%APPDATA%\MinecraftServerManager`, a pliki serwera domyślnie w folderze `MinecraftServer` w katalogu domowym użytkownika (folder wybierasz w kreatorze).

---

## 🛠 Technologie

Python 3.10+ · Tkinter · tylko biblioteka standardowa · Mojang Piston Meta · Fabric Meta · Modrinth API

## ⚠ Zastrzeżenia

Projekt nie jest powiązany z Mojang ani Microsoft. Minecraft jest znakiem towarowym Mojang Synergies AB. Serwer udostępniaj tylko osobom, którym ufasz, i rób kopie zapasowe świata.

## 📄 Licencja

[MIT](LICENSE) — Patryk Wzorek / BeatMesch
