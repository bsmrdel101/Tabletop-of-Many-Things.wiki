Macros are small automated systems that users can create for their game. You can write them with a small scripting language I made called Mithril.

## Variables
```js
var myName = "BEAN";
print myName;
```
Creatures are also able to have variables added to them through the UI.
Example: Adding `layOnHandsPool = 15` to a player inside the character sheet UI.
This could be accessed in a macro like `player.vars["layOnHandsPool"]`

## Tags
Tags are a unique identifier that can be applied to any instance of a token, item, npc, etc. It allows you to select the data connected to the tag.
You can programmatically create and assign tags, or you can manually assign them yourself in the UI.
Example:
```
// Create new tag
tag specialSwordTag;

// Apply tag to item
longsword.tags.add(#specialSwordTag#);

// Can select item
var specialSword = find(#specialSwordTag#);

print specialSword;
```

## Conditionals
```
||  ->  OR
&&  ->  AND
==  ->  IS EQUAL
<   ->  LESS THAN
>   ->  GREATER THAN
<=  ->  LESS THAN OR EQUAL
>=  ->  GREATER THAN OR EQUAL
```
```js
var num1 = 10;
var num2 = 5;

if (num1 + num2 == 15) {
  print "result is 15";
} else {
  print "result is not 15";
}
```

## Selectors
- player
- npc
- creature // Can be either player or npc
- item
- token
- name(NAME)
- tag(#TAG#)

### Creature Specific Selectors
Example:
The `find` method will search for all of something.
Using `find` will expose the `data` variable, which is equal to the current thing being filtered.
In this case `data` equals the current creature data during an iteration.
```js
// sets variable equal to an array of creatures with 50 max hp
var halfHealthCreatures = find(creature.maxHp(50));

// sets variable equal to an array of creatures with half or less hp
var halfHealthCreatures = find(creature.hp(<= data / 2));
```
- hp(NUMBER || EXPRESSION)
- maxHp(NUMBER || EXPRESSION)
- tempHp(NUMBER || EXPRESSION)
- ac(NUMBER || EXPRESSION)
- type(STRING)
- team(ALLY || ENEMY || NEUTRAL)
- size(NUMBER)
- align(LG || CN || CG || etc...)
- ability(NUMBER || EXPRESSION) // Selects any ability that returns true
- str(NUMBER || EXPRESSION)
- dex(NUMBER || EXPRESSION)
- con(NUMBER || EXPRESSION)
- int(NUMBER || EXPRESSION)
- wis(NUMBER || EXPRESSION)
- char(NUMBER || EXPRESSION)
- speed(STRING, NUMBER || EXPRESSION)
- cr(NUMBER || EXPRESSION)
- inventory // Gets array of player inventory

### Item Specific Selectors
- type(STRING)
- lbs(NUMBER || EXPRESSION)
- rarity(STRING)

## Built-in Functions
- shutdown()
- find(SELECTOR) -> any data
- roll(STRING) -> roll

## Triggers
These are the events that start the program. You can use a colon to listen for a more specific event.
Example
```html
<onLoad> // Executes code once when the game has loaded
<onRoll> // Executes when any dice is rolled
```
- onLoad
- onMsg
- onRoll
- onAtk
- onDmg
- onItem
- onCharacter
- onTokenMove
- onTurnStart
- onTurnEnd
- onRoundStart
- onRoundEnd

## Sub Triggers
More specific types of conditionals that can be applied to certain trigger events. Multi-conditional sub triggers are separated by a period.
Example:
```html
<onAtk:dealtByPlayer> // Executes when any player attacks
<onAtk:dealtByPlayer.name("Gillion")> // Executes when specific player attacks
<onAtk:recievedByPlayer.tag(#infected#)> // Executes when player with tag is attacked

<onDmg:dealtByNpc.team(enemy)> // Executes when an enemy deals damage
```
- dealtByPlayer
- recievedByPlayer
- dealtByNpc
- recievedByNpc
- dealtByCreature
- recievedByCreature
- at(SELECTOR)

## Params
Parameters that can be passed in depending on the trigger inside the script.
- roll
- attacker
- target
- player
- creature
- item
- msg
