## Great Weapon Master Feat
```js
// params: roll;
<onDmg:dealtByPlayer.name("Boblin")>

if (roll.total <= 2) {
  roll.reroll();
}
```

## Flanking
```js
// params: attacker, target;
<onAtk:dealtByCreature>

var nearbyTokens = find(token.nextTo(target.token));

var i = 0;
var x = 0;
while (i < nearbyTokens.length) {
  var dist = target.token.size + 1;
  var token = nearbyTokens[i];
  while (x < nearbyTokens.length) {
    var otherToken = nearbyTokens[x];
    if (token != otherToken) {
      if (otherToken.occupies(token.x + dist, token.y + dist)) {
        attacker.applyAdv(1);
        shutdown();
      }
    }
  }
}
```

## Sphere of Spores
```js
// params: token;
<onTokenMove>

var targets = token.tokensInRadius(15);

var i = 0;
while (i < targets.length) {
  var target = targets[i];
  if (target.team == "Enemy" && target.isCreature()) {
    target.damage(1d6 + token.player.level);
  }
}
```

## Decaying
```js
// params: player, targets, spell;
<onPlayerCastSpell>

if (spell.tag == #decaying-spell#) {
  var save = target.invokeSave("con", player.spellSave);
  if (save) {
    target.getEffect("Decaying").reduceLevel(1);
  } else {
    target.getEffect("Decaying").addLevel(1);
  }
}
```

## Lucky Feat
```js
// params: roll;
<onRoll:byPlayer(#lucky#)>

if (roll.roll == 1) {
  roll.reroll();
}
```

## Lay on Hands
First manually create two variables on the player character sheet and a custom button.
`layOnHandsMax = CLASS_LVL("paladin") * 10`
`layOnHandsPool = layOnHandsMax`

Then connect your macro to the custom button.
```js
// params: creature, targets, btn;
<onBtnClick>

var i = 0;
while (i < targets.length) {
  if (creature.vars.layOnHandsPool - btn.data.amount >= 0) {
    targets[i].heal(btn.data.amount);
  }
}
creature.vars.layOnHandsPool -= btn.data.amount;
```
You can also create a macro to reset the layOnHandsPool on a long rest.
(Or add a feature that allows variables to be reset on long rest)
```js
params: creature
<onLongRest:player.class("paladin")>

creature.vars.layOnHandsPool = creature.vars.layOnHandsMax;
```

## Close Quarters Ranged Attack
```js
// params: creature, target;
<onBeforeAtk:dealtByCreature>

var nearbyTokens = find(token.nextTo(creature.token));

if (nearbyTokens.length > 0) {
  creature.effects.add(DISADV(ranged));
}
```

## Order of Scribes Telekinesis Shove
```js
<onAfterAtk:dealtByCreature>

target.pos = pickGridLocation({ origin: target.pos, distance: 1 });
```