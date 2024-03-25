## Rage
```js
RESIST_NONMAGIC(piercing, slashing, bludgeoning);
DMG(2);
ADV_SAVE(str);
```

## Exhaustion
```js
expends: longRest;
levels: 6;
additive: true;

// Effect levels are not additive by default
// This means effects from higher levels don't have the effects of previous levels
// You can set "additive: true" to overwrite this behavior 
(1) {
  DIS_SKILL(all);
}
(2) {
  creature.reduceSpeed(creature.speed / 2);
}
(3) {

}
```
