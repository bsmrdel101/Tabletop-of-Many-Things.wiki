This documentation is incomplete and assumes basic programming knowledge, it's very similar to JavaScript. Viewing existing Examples and experimenting on your own will be the fastest way to learn.

# Basic Syntax
## Variables
```js
var my_name = "Steve";
var hp = 45;
var dead = false;
var item_names = ["Apple", "Sword", "Dagger"];
var item = {name: "Gold", qty: 100};
```

## Conditions
```
||   ->   OR
&&   ->   AND
==   ->   IS EQUAL
<    ->   LESS THAN
>    ->   GREATER THAN
<=   ->   LESS THAN OR EQUAL
>=   ->   GREATER THAN OR EQUAL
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

## Functions
```js
fn sum(num1, num2) {
  return num1 + num2;
}
```

## Loops
```js
for (var i = 0; i < item_names; i++) {
  print item_names[i];
}
```

***

# Triggers
Mithril is an event driven language, event handlers will execute when a certain trigger occurs.
Each event has it's own **context** associated with it.
- `OnLoad`
- `OnPlayerJoin`
- `OnPlayerLeave`
- `OnDeath`
- `OnPlayerDeath`
- `OnRoundStart`
- `OnTurnStart`
- `OnTokenMove`
- `BeforeRoll`
- `AfterRoll`
- `BeforeAtk`
- `AfterAtk`
- `BeforeDmg`
- `AfterDmg`

```js
event BeforeDmg(ctx) {
  ctx.dmg = ctx.dmg / 2;
}
```

# Built-in Methods
## exit
- `exit()`

Immediately stops execution.

## reroll
```js
reroll(times?: number = 1, type?: string = "HIGH") {}
```

- `reroll()`: Reroll once and take the highest result
- `reroll(1, "LOW")`: Reroll once and take the lowest result
- `reroll(4)`: Reroll 4 times and take the highest result

*Examples*
```py
# Great Weapon Master Feat

event BeforeDmg(ctx) {
  if (!ctx.creature.hasFeat("Great Weapon Master")) {
    exit();
  }

  var roll = ctx.roll;

  for (var i = 0; i < roll.diceGroups.length; i++) {
    var group = roll.diceGroups[i];

    for (var j = 0; j < group.rolls.length; j++) {
      var die = group.rolls[j];

      if (die.rolled <= 2) {
        die.reroll();
      }
    }
  }
}
```
```py
# Lucky Feat

event AfterRoll(ctx) {
  if (!ctx.creature.hasFeat("Lucky")) {
    exit();
  }

  if (ctx.roll.type == 20 && ctx.roll.rolled == 1) {
    ctx.roll.reroll();
  }
}
```