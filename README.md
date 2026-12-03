# BEO Supply Level Fix

A patch for **GAMMA Balanced Economy Overhaul (B.E.O.) v1.0** for S.T.A.L.K.E.R. Anomaly G.A.M.M.A., by Expand.

**[Download the latest version](https://github.com/expand0501/beo-supply-level-fix/releases/latest)** · [Русский](#русский)

With B.E.O. the **Duty trader** and the **Freedom trader (Ashot)** never moved past the first supply level, however
high your reputation was.

## The bug

B.E.O. names the supply sections of these two traders `supplies_duty_1..5` and `supplies_freedom_1..5`. Mods that add
their own items to trader stock by supply level ask the game for the level through `trader_autoinject.supply_level`,
which reads the number from the second part of the section name. It works for `supplies_3` but returns nothing for
`supplies_duty_3`, so those mods treated the trader as level 1 (or added nothing). Affected: Weapon Parts Overhaul,
Hideout Furniture, Coffee in the Zone, Dynamic Anomalies Overhaul, AUGmented Weapon Pack, Tommy Gun, ACE52, VSSK,
Axes Remodel, Ithaca M37 and others that use the same lookup.

## The fix

The patch wraps that one lookup and reads the number at the end of the section name. B.E.O.'s own trader stock and
the traders of other factions are not touched. No MCM options, no work per frame, no save data.

## Installation (Mod Organizer 2)

1. Install the zip from [Releases](https://github.com/expand0501/beo-supply-level-fix/releases) as a new mod.
   Load order does not matter.
2. Restart the game. Items are added when a trader restocks, so the higher level shows after the next restock.

Requires GAMMA Balanced Economy Overhaul v1.0 (without it the patch does nothing). Safe to install or remove
mid-playthrough.
Changes per version: [`CHANGELOG.md`](CHANGELOG.md).

## Bug reports

Open an [issue](https://github.com/expand0501/beo-supply-level-fix/issues) with the lines containing `[BEO-fix]` from
`Anomaly\appdata\logs\xray_*.log` (one `supply_level patched` line per game start is normal).

## Credits

- The authors of GAMMA Balanced Economy Overhaul (B.E.O.) and of the GAMMA mods that ship `trader_autoinject`.
- themrdemonized: modded exes.

## License

[CC BY-NC-SA 4.0](LICENSE): you may share and change this mod, including in modpacks, if you credit Expand,
do not use it commercially and keep the same license.

---

## Русский

Патч для **GAMMA Balanced Economy Overhaul (B.E.O.) v1.0** (S.T.A.L.K.E.R. Anomaly G.A.M.M.A.), автор Expand.

**[Скачать последнюю версию](https://github.com/expand0501/beo-supply-level-fix/releases/latest)**

С B.E.O. **торговец Долга** и **торговец Свободы (Ашот)** не поднимались выше первого уровня поставок, как бы высока
ни была репутация.

### Ошибка

B.E.O. называет секции поставок этих торговцев `supplies_duty_1..5` и `supplies_freedom_1..5`. Моды, которые добавляют
свои предметы в ассортимент торговцев по уровню поставок, узнают уровень через `trader_autoinject.supply_level`, а она
читает число из второй части названия секции. Для `supplies_3` это работает, а для `supplies_duty_3` возвращается
пустое значение, поэтому такие моды считали торговца торговцем 1 уровня (или ничего не добавляли). Затронуты: Weapon
Parts Overhaul, Hideout Furniture, Coffee in the Zone, Dynamic Anomalies Overhaul, AUGmented Weapon Pack, Tommy Gun,
ACE52, VSSK, Axes Remodel, Ithaca M37 и другие, использующие ту же проверку.

### Исправление

Патч оборачивает эту проверку и читает число в конце названия секции. Собственный ассортимент B.E.O. и торговцы
других группировок не затрагиваются. Настроек в MCM нет, нагрузки на кадр нет, ничего не сохраняется.

### Установка (Mod Organizer 2)

1. Установите zip из [Releases](https://github.com/expand0501/beo-supply-level-fix/releases) как новый мод.
   Порядок загрузки не важен.
2. Перезапустите игру. Предметы добавляются при пополнении запасов торговца, поэтому новый уровень виден после
   ближайшего пополнения.

Нужен GAMMA Balanced Economy Overhaul v1.0 (без него патч ничего не делает). Можно ставить и удалять в середине
прохождения.

### Сообщить об ошибке

Создайте [issue](https://github.com/expand0501/beo-supply-level-fix/issues) и приложите строки с `[BEO-fix]` из
`Anomaly\appdata\logs\xray_*.log` (одна строка `supply_level patched` при каждом запуске игры - это нормально).

### Лицензия

[CC BY-NC-SA 4.0](LICENSE): мод можно распространять и изменять, в том числе включать в сборки, если указать
автора (Expand), не использовать его в коммерческих целях и сохранить ту же лицензию.
