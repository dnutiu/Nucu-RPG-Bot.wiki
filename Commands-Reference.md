This following pages serves as a reference for the bots commands.

# Dice Commands

### roll, r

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

**add **- Adds the result of two dies.

**sub **- Subtracts the result of two dies.

**adv **- Choses the die with advantage from a roll of two dies.

**dis **- Choses the die with disadvantage from a roll of two dies.



