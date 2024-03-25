### activeCreature
A creature that has been added to the game.
```ts
{
  name: string,
  size: number,
  type: string,
  alignment: string,
  ac: number,
  hp: number,
  maxHp: number,
  tempHp: number,
  hitDice: string,
  str: number,
  dex: number,
  con: number,
  int: number,
  wis: number,
  char: number,
  cr: number,
  xp: number,
  prof: number,
  languages: string[],
  speeds: { name: string, value: number }[],
  proficiencies: { type: 'skill' | 'save', name: string, value: number }[],
  vulnerabilities: string[],
  resistances: string[],
  damageImmunities: string[],
  conditionImmunities: string[],
  senses: { name: string, value: number }[],
  abilities: SpecialAbility[],
  actions: NameDesc[],
  legActions: NameDesc[],
  targets: (Creature | Character)[]
}
```
