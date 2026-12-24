# Flesh Pact

**EN.** Flesh Pact is a work-in-progress Godot 4 prototype of a two-player co-op turn-based card battler with shared health, action points, skill cards, enemy intents and LAN multiplayer over ENet.

**RU.** «Flesh Pact» — прототип кооперативного пошагового карточного баттлера для двух игроков на Godot 4. В репозитории — текущая реализация и игровой дизайн-документ.

## Что уже есть

- общие 100 HP и по 3 очка действия (ОД) у каждого игрока на ход;
- 4 карты навыков: Cleave (6 урона), Guard (+6 щита), War Cry (+3 к следующей атаке), Mend (+10 HP);
- три босса подряд: Goblin Chief, Iron Golem и Shadow Wyvern;
- хост считает состояние боя и синхронизирует его между игроками;
- сетевой режим через `ENetMultiplayerPeer` на UDP-порту `7777`.

## Как запустить матч

1. Установите **Godot 4.7** и импортируйте [`project.godot`](project.godot).
2. Один игрок нажимает **Host**.
3. Второй игрок вводит IP хоста (например, адрес из Hamachi или Radmin VPN) и нажимает **Join** — бой начнётся автоматически.

## Документация

Полное описание механик, ролей и контрактов интеграции находится в [`GDD.md`](GDD.md).
