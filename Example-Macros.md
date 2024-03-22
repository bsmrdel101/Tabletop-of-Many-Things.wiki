## Great Weapon Master Feat
```js
params: roll
<onDmg:dealtByPlayer.name("Boblin")>

if (roll.total <= 2) {
  roll.reroll()
}
```