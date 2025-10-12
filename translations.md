# Introduction
So, you want servant to be on your native language or to fix some translation typos for yourself. You can also change GUI tranlations

# GUI translations
By default only **ru** and **en** translations are available you can check it [here](https://github.com/ALEKSEYR554/fate_custom_wars/tree/master/translations).

To make translation you need to download either `ru.json` or `en.json` and then translate every json **value** to destination language

Example en -> ru
```json
"DO_YOU_WANT_TO_REROLL_QUESTION":"Do you want to reroll?",
```
Turns into 
```json
"DO_YOU_WANT_TO_REROLL_QUESTION":"Вы хотите перебросить?",
```

So you have fully translated file, you must save it as `lang_code.json` currenly only 2 characters long codes are supported (may change in future).

To apply translation you need to create `translation` folder alongside game executable file and place your json file there. It is recommended to place `en.json` to folder as well

# Servant translations
For servant translations you first need to find `translations` variable inside servant file

Tamamo translation example
```json
var translation={
	"en":{
		"First Skill":"Decreases the Phantasm Gauge of one enemy by 1 point, and also doubles the Phantasm power of allies for three turns. (Cooldown - 5)",
		"Second Skill":"Doubles your defense until the end of the turn, and on top of that buff, doubles your defense for three turns. (Cooldown - 6)",
		"Third Skill":"Increases your or an ally's strength by 4 points for three turns (if the main damage is magical, then by 8) and also restores health by 9 points. Also, if opponents have healing or debuff removal skills, then their use will be redirected to this player (Cooldown - 7)",
		"Class Skill 1":"Territory Creation: Captures one cell and five cells around it. All captured cells become a territory where Magic damage ignores magical defence (but not sabes's magical resistance). Standing on these cells Caster raises his Phantasm charge by one point once per turn. This skill can be activated only once.",
		"Class Skill 2":"Divinity: Increases own power by 4 points for three turns. (Cooldown - 8)",
		"Suiten Nikkō Amaterasu Yano Shizu-Ishi":"Suiten Nikkō Amaterasu Yano Shizu-Ishi - Activates the following buffs for the entire team:\nDecreases self and allies' skill cooldowns by 1,\nRestores 13 HP,\nIncreases Phantasm Gauge by 3 points.\n		Overcharge: Activates the following buffs for the entire team:\nDecreases self and allies' skill cooldowns by 2,\nRestores 22 HP,\nIncreases Phantasm Gauge by 6 points."
	}
}
```
You need to copy `"en"` value and save as `lang_code.json`

Example of `ru.json`

```json
{
    "First Skill":"Понижает Шкалу Фантазма одного врага на 1 очко, а также удваивает силу Фантазма союзников на три хода. (Куллдаун - 5)",
    "Second Skill":"Удваивает вашу защиту до конца хода, а также поверх этого баффа удваивает вашу защиту на три хода. (Куллдаун - 6)",
    "Third Skill":"Увеличивает силу вашу или союзника на 4 очка на три хода (если основной урон магический, то на 8), а также восстанавливает здоровье на 9 очков. Также, если у противников есть навыки лечения или снятия дебаффов, то их использование будет перенаправлено на этого игрока (Куллдаун - 7)",
    "Class Skill 1":"Создание Территории: Захватывает одну клетку и пять клеток вокруг нее. Все захваченные клетки становятся территорией, где Магический урон игнорирует магическую защиту (но не магическое сопротивление Сэйберов). Стоя на этих клетках Кастер повышает свой заряд Фантазма на одно очко раз в ход. Этот навык можно активировать только один раз.",
    "Class Skill 2":"Божественность: Увеличивает собственную силу на 4 очка на три хода. (Куллдаун - 8)",
    "Suiten Nikkō Amaterasu Yano Shizu-Ishi":"Suiten Nikkō Amaterasu Yano Shizu-Ishi - Активирует следующие баффы для всей команды:\nПонижает куллдаун навыков себе и союзникам на 1,\nВосстанавливает 13 HP,\nУвеличивает Шкалу Фантазма на 3 очка.\n		Оверчардж: Активирует следующие баффы для всей команды:\nПонижает куллдаун навыков себе и союзникам на 2,\nВосстанавливает 22 HP,\nУвеличивает Шкалу Фантазма на 6 очков."
}
```

After translation you need to place this json to servant folder to apply.

**WARNING**: you need translated GUI for your language to work as game set descriptions language based on GUI translation files. And you need to choose this lang in settings