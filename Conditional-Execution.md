The Jai syntax of the conditional code execution is similar to other languages but is terser and simpler.

## If statement
``` cpp
// Jai doesn't require parenthesis to evaluate the condition
if a == b return;
if a > b set_position(p1, p2);
else set_position(p2, p1);

But it is possible to use parenthesis to combine and control the evaluation order of the conditions
if player.alive && ( player.armor < ARMOR_DEPLETED || player.armor_type == Armor_types.CHAIN_MAIL ){
  play_sound (Sounds.ARMOR_BROKEN);
}

```
## Else statement
``` cpp
// else statement can run immediately after an if statement
if flag a = 0;
else a = 1;

// or it is possible to use curly braces to create chains of conditions
if monster.is_hit {
  monster.life -= hit_damage;
  if monster.life <= 0 { 
    // increment score
    ...
  } else if monster.life <= ALMOST_DIED {
    // pass in berserker mode
    ...
  } else {
    // seek the player
    ...
  }
}
```
## Switch statement
``` cpp

```