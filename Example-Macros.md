## Great Weapon Master Feat
```js
params: roll;
<onDmg:dealtByPlayer.name("Boblin")>

if (roll.total <= 2) {
  roll.reroll();
}
```

## Flanking
```js
params: attacker, target;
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
params: token;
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
params: player, targets, spell;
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
params: roll;
<onRoll:byPlayer(#lucky#)>

if (roll.roll == 1) {
  roll.reroll();
}
```