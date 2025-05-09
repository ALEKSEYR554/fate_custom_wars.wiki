# Introduction
This guide provides a method for adapting a servant from FGO into Fate/Custom Wars. If you want to create your own character, just come up with stats and 3 skills for it and follow guide

# Beginning
So for example let's take make Mysterious Heroine X (Alter)

First we gona make text bio with stats and skills

# Stats

Let's go to wiki and grab stats for MHXA
<<<<<<< HEAD
Stats |
--- 
Strength: A|
Endurance: B|
Agility: B|
Mana: A+|
Luck: C|
NP: A++|
=======
Stats | Rank|
--- |---|
Strength| A|
Endurance| B|
Agility| B|
Mana| A+|
Luck| C|
NP| A++|
>>>>>>> 22b01ae2acbff43a719e69e5eeec6acf9bdd8d7e

So we need to correlate the Rank of the stat with the value in the table and write it to a certain variable.

## Stats Table
Rank |Strength|Endurance|
-----|-----|---|
EX   | 10  |  38|
A    | 5   |  30|
B    | 4   |  28|
C    | 3   |  26|
D    | 2   |  24|
E    | 1   |  22|

The main omission here is that pluses in stats don't matter. In case of Endurance you can just add +1 hp for every plus in stat but for Attack you can do this only on A rank. So **REBALANCE SUGGESTIONS ARE WELCOMED**

Rank |Magical Defence| Magical Power|
-----|-----|---|
EX   | 10  |  15|
A    | 5   |  10|
B    | 4   |  8|
C    | 3   |  6|
D    | 2   |  4|
E    | 1   |  2|

Magic defense depends on magic stat, because many servants have passive magic resistance, and if we enable it for every servant, the uniqueness of Saber class will disappear. Sabers first subtract magic defense from stats and then divide the magic damage they receive by 2. While others just substract

Ok now we correlated all the Ranks to the stat, time to fill up all this


# Default Stat

All servant templates has `default_stats` at the beginning we just need to fill corresponding variables
```json
const default_stats={
	"hp":38,
	"servant_class":"Berserker",
	"ideology":["Neutral","Evil"],
	"attack_range":1,
	"attack_power":5,
	"agility":"B",
	"endurance":"B",
	"luck":"C",
	"magic":{"Rank":"A+","Power":0,"resistance":6},
	"traits":["Arthur", "Artoria Face", "Dragon", "Enuma Elish Nullification", "Hominidae Servant", "Humanoid", "King", "Round Table Knight", "Servant", "Seven Knights Servant", "Spaceflight-able Servant"]
}
```
About attack_range. In short Archers, Moon Cancers has 3 range, lancers has 2 range, everyone else has 1 range. Foreigner has an attack range of either 2 or 3. But you can look at attack animations and decide what range to set.


# Passive Skills
Her passive class skills are: Mad Enhancement and Altereactor. Wiki says 
```
Mad Enhancement (C Rank): Apart from the imposed mission, her “Berserkerness” is now fading away
Altereactor (A Rank): By means of the rare element Alternium, energy of various things is transformed into Magical Energy. Mainly sugar.An Alternium crystal embedded within her Mana Conversion Altereactor Engine converts calories into magical energy. "Japanese Wasanbon sugar's elemental balance has the best conversion rate. Oh, and I want green tea," she emphasizes.
```
All berserkers by default has Mad Enhancement that removes the ability to use skills while active. If her “Berserkerness” is fading away so let's let her use 1 skill during it. So we have First Class Skill named `Class Skill 1` <- EXACTLY this


```json
"Class Skill 1":{
	"Type":"Buff Granting",#this is buff granting
	"Rank":"C",#rank
	"Cooldown":15,#Mad Enchancment has huge cooldown
	"Description":"Doubles Strength, but loses the ability to use more than one skill. (Cannot be activated during active skills) (Cooldown - 15)",
	"Effect":[#Array of effects
        {"Buffs":[
            {"Name":"Madness Enhancement",#Madness Enhancement is called in script
            "Duration":3,
            "Can Use 1 Skill":true,#MOST berserkers doen't have it
            "Power":2}#X times ATK Up
            ],
        "Cast":"Self"}#Who to cast to. Depends on skills
        ]
}
```

So what about second one? It says she has literaly engine inside her so we can interpret it as NP gauge charge per 2 turn.

This is **PASSIVE** skill so it work **CONSTANTLY** we need to add special variable for it
```json
var passive_skills=[
	{"Name":"Altereactor",
		"Types":["Buff Positive Effect"],
		"Trigger":"Turns Dividable By Power",
		"Power":2,
		"Effect On Trigger":
			{"Buffs":[
				{"Name":"NP Gauge",
					"Duration":0,
					"Power":1}
				],
				"Cast":"self"},
	}
]
```
Just copy this right before `var skills=` line.

It's a compound skill including `Trigger` expression. We what it to work every 2 turn, so turn must be Dividable by 2, so trigger is `"Turns Dividable By Power"` and we MUST add `"Power"` value for it to work. Next we need to specify WHAT should happen when trigger activates. We adding `"Effect On Trigger"` where we write buff used when trigger activates.

Buff `"Altereactor"` is not default buff incuded in `Globals.buffs_types` so we **HAVE TO** include `"Types":["Buff Positive Effect"]`
# Personal Skills
So it is time for personal skills.

What do we have here
```
∞ Chestnut Paste EX
Increases own healing received for 3 turns.
Recovers own HP.
Recovers own HP by 1000 every turn for 3 turns.
Increases own critical damage of Quick Cards for 1 attack, 3 turns.
Increases own critical damage of Arts Cards for 1 attack, 3 turns.
Increases own critical damage of Buster Cards for 1 attack, 3 turns.
``` 
We do have neither Quick or Arts of Buster cards in boardgame-like game so lets make it increase Increace Attack by 3 points for three attacks for three turns. She first increase own healing recieved and THEN heals and applys regeneration. It's said that she increases her heal by 50% so we increasing heal by 2 times.

```json
"First Skill":{#FIRST SKILL
	"Type":"Buff Granting",
	"Rank":"EX",
	"Cooldown":7,
	"Description":"∞ Chestnut Paste: EX - Restores own health by 7 points, then restores own health by 4 points over three turns, and also increases Strength by 3 points for three attacks and for three turns. (Cooldown - 7)",
	
	"Effect":[
		{"Buffs":[
            {"Name":"ATK Up",
                "Trigger": "Success Attack",
                "Types":["Buff Positive Effect"],
                "Total Trigger Uses":3,
                "Duration":3,
                "Power":3},
            {"Name":"HP Recovery Up X",
                "Duration":6,
                "Power":2},
            {"Name":"Heal",
                "Power":7},
            {"Name":"Heal Each Turn",
                "Types":["Buff Positive Effect"],
                "Duration":3,
                "Trigger": "End Turn",
                "Effect On Trigger":
                    {"Buffs":[
                        {"Name":"Heal",
                            "Power":4}
                        ],
                        "Cast":"Self"
                    }}
            ],
        "Cast":"Self"
        },
	]
},
```
So we encounter new type of buff that lasts only for 3 times. As before we need to specify WHEN (`"Trigger"`) usage reduces and HOW MANY (`"Total Trigger Uses"`) uses it has

Regenerations acts like passive skill above but with different trigger

Second skill is one of "difficult" as I might say. In FGO it's said
```
Increases own Quick performance for 3 turns.
Gains critical stars
```
So we can just boldly make it "ATK Up by 3 points and Increase Crit Chance" but in this game we want servant to be more lore accurate so lets see what wiki says about it

```
Although it seems she idles her time away every day, in truth she was quietly getting deeper in the thoughts that lead to the meaning of enlightenment... It’d be nice if that was like that, her insatiable and lazy mind that vaguely seeks a wish, has further refined and pushed her sword technique to the extreme.
```

So she is quick when she wants to so let's interpret it as +1 while evading attack. This method of adapting servants makes game more unique I guess and make servant more different from each other (especially the early one). And add Increase Crit Chance

```json
"Second Skill":{
	"Type":"Buff Granting",
	"Rank":"C+",
	"Cooldown":9,
	"Description":"Instantaneous Shadowless Blade: C+ - Increases own Agility (Rolled result during dodge will be higher by one) for three turns, and also increases the chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 9)",
	
	"Effect":[
		{"Buffs":[
			{"Name":"Dice +",
                "Action":"Evade",
				"Duration":3,
				"Power":1 #1 point
            },
            {"Name":"Critical Hit Rate Up",
                "Crit Chances":[1,6],
                "Duration":3
            }
				],
		"Cast":"Self"}
		]
},
```
And the last one
```
Reduces one ally's critical star absorption by 100% for 1 turn.
Increases party's attack for 3 turns. 
```

Ok another buff we can not adapt lets see what wiki says
```
Dark teachings about how to be an emperor taught by the teacher Master Agravain. While reading the flow of battle, controlling equals from the shadows, the essence is in various wiles trying to bring out their capabilities to the utmost.
```
And we completly lost because no useful info. SO lets adapt FGO skill boldly. Crit chance UP and ATK up.
```json
"Third Skill":{
	"Type":"Buff Granting",
	"Rank":"C",
	"Cooldown":7,
	"Description":"Sovereign's Invisible Hand: C - Increases Strength for self and allies by 2 points for three turns, and also increases their chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 7)",
	
	"Effect":[
		{"Buffs":[
			{"Name":"ATK Up",
				"Duration":3,
				"Power":2},
            {"Name":"Critical Hit Rate Up",
                "Crit Chances":[1,6],
                "Duration":3}
			],
			"Cast":"All Allies"}
		]
}
```
Nothing new here so lets move to the last part - Phantasm

# Phantasm

Here is the most basic Phantasm

```json
var phantasms={
	"Cross Calibur":{
		"Rank":"EX",
		"Description":"""Dash: Deals 7 damage to one opponent within a radius of three cells. 
Dash: Deals 14 damage to one opponent within a radius of three cells.
	""",
		"Overcharges":
			{"Default":
				{"Cost":6,"Attack Type":"Single In Range","Range":3,"Damage":7},
			"Overcharge":
				{"Cost":12,"Attack Type":"Single In Range","Range":3,"Damage":14},
		}
	}
}
```
Every phantasm **must** have `"Cost"`, `"Attack Type"`,`"Damage"` and in most cases `"Range"`.

|Attack Type|Feature|
|---|---|
|Buff Granting|Must have "Effect" value, treat it as skill. Ignores "Range" and "Damage" values|
|Single In Range|Must have "Range" value|
|Line|Must have "Range" value|
|Single In Range|Must have "Range" value|
|All Enemies In Range|Must have "Range" value|
|Bomb|Must have "Range" and "AOE_Range" value. The "Range" is before the first opponent. The "AOE_Range" is for opponents around the first opponent |


But as you see most basic phantasm has nothing special to offer this is when optional values come in Hand

|Param|Description|
|---|---|
|Effect Before Attack|Apply buff(s) before phantasm attack|
|Effect After Attack|Apply buff(s) after phantasm attack|
|effect_on_success_attack|Apply buff(s) on succes attack. You can specify `"phantasm attacked"` in `"Cast"` to apply a buff only to those hit by phantasm |
|Phantasm Buffs|Buff(s) that counts **only** during phantasm damage calculation|

So, MHXA's phantasm does extra damage to Good and Saber class servants, so we need only `"Phantasm Buffs"` param

```json
var phantasms={
	"Cross Calibur":{
		"Rank":"EX",
		"Description":"""Cross-Calibur: Deals 7 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3.
Overcharge: Deals 14 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3.
	""",
		"Overcharges":
			{"Default":
				{"Cost":6,"Attack Type":"Single In Range","Range":3,"Damage":7,
				"Phantasm Buffs":[
                    {"Name":"ATK Up Against Class",
                        "Class":"Saber",
                        "Power":3},
                    {"Name":"ATK Up Against Alignment",
                        "Alignment":"Good",
                        "Power":3},
                    ]
				},
			"Overcharge":
				{"Cost":12,"Attack Type":"Single In Range","Range":3,"Damage":14,
				"Phantasm Buffs":[
                    {"Name":"ATK Up Against Class",
                        "Class":"Saber",
                        "Power":3},
                    {"Name":"ATK Up Against Alignment",
                        "Alignment":"Good",
                        "Power":3},
                    ]
				},
		}
	}
}
```

# Finish Up

So we have text description of our servant

```markdown
Name: Mysterious Heroine X (Alter)
Alignment: Neutral Evil
Class: Berserker
Strength: A (5 damage points)
Endurance: B (Hit Points: 38)
Agility: B (+1 to the rolled result when evading)
Luck: C
Magic: A+ (Magic Defense - 6)
Noble Phantasm: A++
Class Skills:
- Alter Reactor - Passively restores Noble Phantasm Gauge by one point every two turns.
- Mad Enhancement - Doubles Strength, but loses the ability to use more than one skill. (Cannot be activated during active skills) (Cooldown - 15)

Personal Skills:
1) ∞ Chestnut Paste: EX - Restores own health by 7 points, then restores own health by 4 points over three turns, and also increases Strength by 3 points for three attacks and for three turns. (Cooldown - 7)
2) Instantaneous Shadowless Blade: C+ - Increases own Agility (Rolled result during dodge will be higher by one) for three turns, and also increases the chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 9)
3) Sovereign's Invisible Hand: C - Increases Strength for self and allies by 2 points for three turns, and also increases their chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 7)

Noble Phantasm:
Cross-Calibur: Deals 7 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3.
Overcharge: Deals 14 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3.
```


Ok, she is berseker so we are taking berserker template
and here is final result

```GDScript
extends Node2D

@onready var players_handler = self.get_parent()

const default_stats={
	"hp":38,
	"servant_class":"Berserker",
	"ideology":["Neutral","Evil"],
	"attack_range":1,#most berserkers has range=1
	"attack_power":5,#check table info
	"agility":"B",
	"endurance":"B",
	"luck":"C",
	"magic":{"Rank":"A+","Power":0,"resistance":6},#check table info
	"traits":["Arthur", "Artoria Face", "Dragon", "Enuma Elish Nullification", "Hominidae Servant", "Humanoid", "King", "Round Table Knight", "Servant", "Seven Knights Servant", "Spaceflight-able Servant"]
}

var servant_class
var ideology
var attack_range
var attack_power
var agility
var endurance
var hp
var luck
var magic
var traits=[]

var buffs=[]
var skill_cooldowns=[]
var additional_moves=0
var additional_attack=0
var current_weapon="Scythe"#if character doen't have weapon then dont touch it
var phantasm_charge=0

func _ready():
	servant_class=default_stats["servant_class"]
	ideology=default_stats["ideology"]
	attack_range=default_stats["attack_range"]
	attack_power=default_stats["attack_power"]
	agility=default_stats["agility"]
	endurance=default_stats["endurance"]
	hp=default_stats["hp"]
	magic=default_stats["magic"]
	luck=default_stats["luck"]
	traits=default_stats["traits"]
	for i in skills.size():
		skill_cooldowns.append(0)
	pass # Replace with function body.

var passive_skills=[
	{"Name":"Buff In Range",
		"Display Name":"Altereactor",
		"Types":["Buff Positive Effect"],
		"Trigger":"Turns Dividable By Power",
		"Power":2,
		"Effect On Trigger":
			{"Buffs":[
				{"Name":"NP Gauge",
					"Duration":0,
					"Power":1}
				],
				"Cast":"self"},
	}
]
var skills={
"First Skill":{
	"Type":"Buff Granting",
	"Rank":"EX",
	"Cooldown":7,
	"Description":"∞ Chestnut Paste: EX - Restores own health by 7 points, then restores own health by 4 points over three turns, and also increases Strength by 3 points for three attacks and for three turns. (Cooldown - 7)",
	
	"Effect":[
		{"Buffs":[
            {"Name":"ATK Up",
                "Trigger": "Success Attack",
                "Types":["Buff Positive Effect"],
                "Total Trigger Uses":3,
                "Duration":3,
                "Power":3},
            {"Name":"Heal",
                "Power":7},
            {"Name":"Heal Each Turn",
                "Types":["Buff Positive Effect"],
                "Duration":3,
                "Trigger": "End Turn",
                "Effect On Trigger":
                    {"Buffs":[
                        {"Name":"Heal",
                            "Power":4}
                        ],
                        "Cast":"Self"
                    }}
            ],
        "Cast":"Self"
        },
	]
},

"Second Skill":{
	"Type":"Buff Granting",
	"Rank":"C+",
	"Cooldown":9,
	"Description":"Instantaneous Shadowless Blade: C+ - Increases own Agility (Rolled result during dodge will be higher by one) for three turns, and also increases the chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 9)",
	
	"Effect":[
		{"Buffs":[
			{"Name":"Dice +",
                "Action":"Evade",
				"Duration":3,
				"Power":1#1 point
            },
            {"Name":"Critical Hit Rate Up",
                "Crit Chances":[1,6],
                "Duration":3
            }
				],
		"Cast":"Self"}
		]
},

"Third Skill":{
	"Type":"Buff Granting",
	"Rank":"C",
	"Cooldown":7,
	"Description":"Sovereign's Invisible Hand: C - Increases Strength for self and allies by 2 points for three turns, and also increases their chance of critical attacks (1 and 6 on the second die are considered a critical attack) for three turns. (Cooldown - 7)",
	
	"Effect":[
		{"Buffs":[
			{"Name":"ATK Up",
				"Duration":3,
				"Power":2},
            {"Name":"Critical Hit Rate Up",
                "Crit Chances":[1,6],
                "Duration":3}
			],
			"Cast":"All Allies"}
		]
},
"Class Skill 1":{
	"Type":"Buff Granting",
	"Rank":"C",
	"Cooldown":15,
	"Description":"Doubles Strength, but loses the ability to use more than one skill. (Cannot be activated during active skills) (Cooldown - 15)",
	"Effect":[
	{"Buffs":[
		{"Name":"Madness Enhancement",
		"Duration":3,
        "Can Use 1 Skill":true,
		"Power":2}
		],
	"Cast":"Self"}
	]}
}

var phantasms={
	"Cross Calibur":{
		"Rank":"EX",
		"Description":"""Cross-Calibur: Deals 7 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3.
Overcharge: Deals 14 damage to one opponent within a radius of three cells. If the opponent is a Saber, the damage dealt is increased by 3 points. If the opponent has a Good Alignment, the damage dealt is increased by 3. 
	""",
		"Overcharges":
			{"Default":
				{"Cost":6,"Attack Type":"Single In Range","Range":3,"Damage":7,
				"Phantasm Buffs":[
                    {"Name":"ATK Up Against Class",
                        "Class":"Saber",
                        "Power":3},
                    {"Name":"ATK Up Against Alignment",
                        "Alignment":"Good",
                        "Power":3},
                    ]
				},
			"Overcharge":
				{"Cost":12,"Attack Type":"Single In Range","Range":3,"Damage":14,
				"Phantasm Buffs":[
                    {"Name":"ATK Up Against Class",
                        "Class":"Saber",
                        "Power":3},
                    {"Name":"ATK Up Against Alignment",
                        "Alignment":"Good",
                        "Power":3},
                    ]
				},
		}
	}
}





func _on_button_pressed():
	print(self.name)
	print("buff="+str(buffs))
	pass # Replace with function body.

```