## Great Weapon Master Feat
```js
params: roll
<onDmg:dealtByPlayer.name("Boblin")>

if (roll.total <= 2) {
  roll.reroll()
}
```

## Flanking
```js
params: attacker, target
<onAtk:dealtByCreature>

var advCount = 0
var nearbyTokens = find(token.nextTo(target.token))

var i = 0
var x = 0
while (i < nearbyTokens.length) {
  var dist = target.token.size + 1
  var token = nearbyTokens[i]
  while (x < nearbyTokens.length) {
    var otherToken = nearbyTokens[x]
    if (token != otherToken) {
      if (otherToken.occupies(token.x + dist, token.y + dist)) {
        advCount += 1
      }
    }
  }

  attacker.applyAdv(advCount)
}
```