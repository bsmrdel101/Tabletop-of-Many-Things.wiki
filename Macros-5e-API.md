~ = DM only

# Game
- `getGame()` -> Game
- `getUsers()` -> User[]
- `shortRest()` -> void
- `longRest()` -> void


# Characters
- `getAllCharacters()` -> Character[]
- `getCharactersByTag(tag: string)` -> Character[]
- `getCharacter(selector: string)` -> Character
- `Character.grantXp(amount: number)` -> void
- `Creature.inspire(amount?: number = 1)` -> void


# Creatures
- `getAllCreatures()` -> Creature[]
- `getCreaturesByTag(tag: string)` -> Creature[]
- `getCreature(selector: string)` -> Creature
- `Creature.damage(amount: number)` -> void
- `Creature.heal(amount: number)` -> void
- `Creature.temp(amount: number)` -> void
- `Creature.damageMaxHp(amount: number)` -> void
- `Creature.damageAbility(type: string, amount: number)` -> void
- `Creature.overrideAbility(type: string, amount: number)` -> void
- `Creature.modifyAC(amount: number)` -> void
- `Creature.modifyInit(amount: number)` -> void
- `Creature.applyEffect(effect: Effect, duration?: number)` -> void
- `Creature.invokeSave(type: string, dc: number)` -> boolean
- `Creature.invokeCheck(type: string, dc: number)` -> boolean
- `Creature.invokeSkillCheck(type: string, dc: number)` -> boolean
- `Creature.giveItem(item: Item, qty?: number = 1)` -> void
- `Creature.removeItem(item: Item, qty?: number = 1)` -> void
- `Creature.giveCurrency(type: string, amount: number)` -> void
- `Creature.removeCurrency(type: string, amount: number)` -> boolean
- `Creature.rollInit()` -> void
- `Creature.attack(name: string, target?: Creature)` -> void


# NPC
- `getAllNpcs()` -> Creature
- `getNpcsByTag(tag: string)` -> Creature[]
- `NPC.changeTeam(team: string)` -> void


# Board

- `getAllTokens()` -> Token[]
- `getTokensAtCoord(x: number, y: number)` -> Token[]
- `getTokensByTag(tag: string)` -> Token[]
- `Token.getAdjacentTokens()` -> Token[]
- `Token.getTokensInMeleeReach()` -> Token[]
- `Token.moveTo(x: number: y: number)` -> boolean
- `Token.remove()` -> void
- ~ `changeMap(name: string)` -> void


# Chat

- `sendMsg(content: string, sender?: string)` -> void
- `User.sendMsg(content: string, sender?: string)` -> void


# Dice Box

- `roll(amount: number, type: 4 | 6 | 8 | 10 | 12 | 20 | 100, mod?: number)` -> Roll
- `hiddenRoll(amount: number, type: 4 | 6 | 8 | 10 | 12 | 20 | 100, mod?: number)` -> Roll


# Initiative Tracker

- `getInitOrder()` -> Creature[]
- ~ `rerollInit()` -> void
- `Creature.setInit(value: number)` -> void
- ~ `nextRound()` -> void
- ~ `prevRound()` -> void
- `nextTurn()` -> void
- `prevTurn()` -> void
- ~ `clearInit()` -> void
- ~ `cleanInit()` -> void
- ~ `endInit()` -> void