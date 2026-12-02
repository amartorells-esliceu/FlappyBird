# Flappy Bird - Godot 4

Rèplica del clàssic joc **Flappy Bird** desenvolupada amb **Godot Engine 4.7.2** i **GDScript**.

## 📥 Descàrregues
Pots descarregar l'executable llest per jugar (sense necessitat d'instal·lar Godot) des de l'apartat de [Releases](https://github.com/amartorells-esliceu/FlappyBird/releases):

* **Linux:** Descarrega la release `v1.0.0-linux`, descomprimeix el fitxer i executa `Flappy Bird.x86_64` (assegura't que tingui permisos d'execució amb `chmod +x`).
* **Windows:** Descarrega la release `v1.0.0-windows`, descomprimeix el `.zip` i obre `Flappy Bird.exe`.
* **Web:** Descarrega la release `v1.0.0-web` i serveix els fitxers amb un servidor web local (per exemple, `python3 -m http.server`).

## 🎮 Com jugar
* **Clic esquerre del ratolí:** Comença la partida i fa volar l'ocell.
* **Objectiu:** Esquiva les canonades i aconsegueix la màxima puntuació possible.

## 📁 Estructura del projecte
* `flappy_bird_assets/` — Sprites i recursos gràfics del joc.
* `scenes/` — Escenes del joc (`Main`, `Bird`, `Pipe`, `Ground`, `GameOver`).
* `scripts/` — Lògica i comportament en GDScript.

## 🚀 Com executar el codi font
1. Clona aquest repositori:
   `git clone https://github.com/amartorells-esliceu/FlappyBird.git`
2. Obre **Godot Engine 4**, prem **Importa** i selecciona el fitxer `project.godot`.
3. Prem **F5** per iniciar el joc.
