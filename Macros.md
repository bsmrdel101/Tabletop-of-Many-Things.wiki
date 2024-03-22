Macros are small automated systems that users can create for their game. You can write them with a small scripting language I made called Mithril.

## Variables
```js
var myName = "BEAN"
print myName
```

## Tags
Tags are a unique identifier that can be applied to any instance of a token, item, npc, etc. It allows you to select the data connected to the tag.

Example:
```
// Create new tag
tag #specialSword

// Apply tag to item
longsword.tags.add(#specialSword)

// Can select item
var specialSword = find(#specialSword)

print specialSword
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
var num1 = 10
var num2 = 5

if (num1 + num2 == 15) {
  print "result is 15"
} else {
  print "result is not 15"
}
```

## Triggers
These are the events that start the program. You can use a colon to listen for a more specific event.
- onLoad
- onMsg
- onRoll
- onAtk
- onDmg
- onItem
- onCharacter

## Sub Triggers
More specific types of conditionals that can be applied to certain trigger events.
Example:
```html
<onAtk:dealtByPlayer> // Executes when any player attacks
<onAtk:dealtByPlayer:name(Gillion)> // Executes when specific player attacks
<onAtk:recievedByPlayer:tag(#infected)> // Executes when player with tag is attacked
```
- dealtByPlayer
- recievedByPlayer
- team(ALLY || ENEMY || NEUTRAL)
- name(NAME)
- tag(#TAG)
