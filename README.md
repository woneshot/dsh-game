<div align="center">
  <h1>Flesh Pact · dsh-game</h1>
  <p><strong>Co-op turn-based card battler prototype with LAN multiplayer</strong><br/>
  <em>Кооперативный карточный баттлер с LAN-мультиплеером</em></p>
  <p>
    <img src="https://img.shields.io/badge/Godot-4.7-478CBF?logo=godotengine&logoColor=white" alt="Godot 4.7">
    <img src="https://img.shields.io/badge/GDScript-Prototype-yellow" alt="GDScript prototype">
    <img src="https://img.shields.io/badge/Genre-Turn--Based%20Battler-8B5CF6" alt="Turn-based battler">
    <img src="https://img.shields.io/badge/Network-ENet%20LAN-4A90E2" alt="ENet LAN">
  </p>
</div>

## Overview · Обзор

**Flesh Pact** is an early co-op turn-based battler prototype in **Godot 4.7**. Two players share health and energy, play cards from a small skill set and fight a sequence of bosses over a host-authoritative ENet connection.

**Flesh Pact** — ранний прототип кооперативного пошагового баттлера на **Godot 4.7**. Два игрока делят здоровье и энергию, разыгрывают карты навыков и сражаются с боссами через host-authoritative соединение ENet.

## Highlights · Что внутри

- **Two-player co-op** — shared 100 HP pool and 3 energy per player per turn  
  *Кооператив на двоих — общее здоровье 100 HP и 3 энергии на игрока за ход*
- **Card skills** — Cleave, Guard, War Cry and Mend with damage, shield, buff and heal  
  *Карты навыков — Cleave, Guard, War Cry и Mend: урон, щит, бафф и лечение*
- **Boss encounters** — three enemies with host-synchronized enemy turns  
  *Боссы — три противника с синхронизированными ходами врага*
- **LAN multiplayer** — ENet host/join on UDP port `7777`  
  *LAN-мультиплеер — host/join через ENet на UDP-порту `7777`*
- **UI contracts** — separate `core/` battle logic and `ui_entities/` frontend components  
  *UI-контракты — отдельные `core/` для боевой логики и `ui_entities/` для интерфейса*

## Run · Запуск

Open `project.godot` in **Godot 4.7** and press `F5`, or run:

```bash
godot --path .
```

1. One player hosts the game on port `7777`.  
   *Первый игрок создаёт игру на порту `7777`.*
2. The second player joins by the host's LAN IP.  
   *Второй игрок подключается по LAN-IP хоста.*

## Structure · Структура

| Path | Purpose · Назначение |
| --- | --- |
| `core/` | Battle loop, networking, game data, main menu · Боевой цикл, сеть, данные и меню |
| `ui_entities/` | Cards, enemy view and test sandbox · Карты, вид врага и тестовая сцена |
| `assets/` | Enemy art, backgrounds and skill icons · Арт врагов, фоны и иконки навыков |
| `GDD.md` | Game design and integration contract · Геймдизайн и контракт интеграции |

## Docs · Документация

- [Game design & technical spec / Геймдизайн и техспек](GDD.md)
