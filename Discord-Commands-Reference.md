This following pages serves as a reference for the bots commands.

# Simple Commands

## Dice commands

The dice commands lets you roll dices.

### roll, r - Rolls one or more dies.

Usage: .roll <die expression>

The **roll** command rolls a die.

You can roll a simple die: 

```
.roll d20
```

You can also roll a complex die with modifiers and two number of rolls which are going to be added together:

```
.roll 2d20+5
```

If you need to roll multiple different dies to add their result together you can use the **add** operator:

```
.roll d20 add d8
```

Operators:

**add** - Adds the result of two dies.

**sub** - Subtracts the result of two dies.

**adv** - Choses the die with advantage from a roll of two dies.

**dis** - Choses the die with disadvantage from a roll of two dies.

### roll_advantage, ra - Rolls a die with advantage.

Unlike the `roll` command you can only use this command with a single die.

The command will roll the die two times and picks the one which has advantage (is greater than the other).

```
.roll_advantage d20
```

### roll_disadvantage, rd - Rolls a die with disadvantage.

Unlike the `roll` command you can only use this command with a single die.

The command will roll the die two times and picks the one which has disadvantage (is lesser than the other).

```
.roll_disadvantage d20
```

# Interactive Commands

Interactive commands come with autocompletes and custom/optional parameters.

## Pathfinder Wiki Commands

The pathfinder wiki command allows you to search the [Pathfinder Wiki](https://pathfinderwiki.com/wiki/Pathfinder_Wiki) without leaving the discord channel.

### pf-wiki-lookup

Looks up a page on the wiki and outputs the link to that page onto the channel.

Example usage:
```
/pf-wiki-lookup query query: Zombie
```
