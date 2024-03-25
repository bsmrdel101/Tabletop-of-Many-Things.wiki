## Rage
```js
MAGIC_RESIST(piercing, slashing, bludgeoning);
DMG(2);
ADV_SAVE(str);
```

## Exhaustion
```js
expends: longRest;
levels: 6

// Effect levels are not additive, unless specified with "INCLUDE()" or set "additive: true" and the top
(1) {
  DIS_SKILL(all);
}
(2) {
  INCLUDE(1);
  creature.reduceSpeed(creature.speed / 2);
}
(3) {
  INCLUDE(<2);
}
```
