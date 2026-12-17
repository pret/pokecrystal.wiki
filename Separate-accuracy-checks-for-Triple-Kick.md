### Preface

Triple Kick is a rather unique move. It was the first multi-hit move that increases its damage with each successive hit, and starting in generation 3, it became the first multi-hit move where each of its hits had a separate accuracy check (and for a long time, it was the only move to have these qualities). The latter half is not the case in its debut generation, though.

Triple Kick's hit count is randomly generated like the other multi-hit moves. Because of this, it has an equal chance to hit one, two, or three times. That would be fine for standard multi-hit moves with static base power, but the problem with Triple Kick is that you end up dealing way less damage on average due to its low starting base power of 10. The separate accuracy checks introduced in generation 3 allowed it to hit the max number of hits more than twice as often compared to generation 2, and it deals more damage on average because of that.

Here's how you can give Triple Kick a much needed buff!

## Contents
1. [How endloop works (optional reading)](#1-How-endloop-works-optional-reading)
2. [What we need to change](#2-What-we-need-to-change)
3. [Make Triple Kick always try to hit 3 times](#3-Make-Triple-Kick-always-try-to-hit-3-times)
4. [Make each loop pass an accuracy check to continue](#4-Make-each-loop-pass-an-accuracy-check-to-continue)
5. [Make sure everything still works (it doesn't)](#5-Make-sure-everything-still-works-it-doesnt)

## 1. How endloop works (optional reading)

In [engine/battle/effect_commands.asm](../blob/master/engine/battle/effect_commands.asm), go to BattleCommand_EndLoop. This is the function responsible for looping move commands for multi-hit attacks. It loads wPlayerRolloutCount/wEnemyRolloutCount into de & and wPlayerDamageTaken/wEnemyDamageTaken into bc. These addresses will be used to keep track of how many times a move still needs to hit and how many times a move will hit respectively. The function then checks to see if we're currently looping. If not, it starts checking which move has been called. We can skip to where it checks for Triple Kick.

```diff
	cp EFFECT_TRIPLE_KICK
	jr nz, .not_triple_kick
    .reject_triple_kick_sample
	call BattleRandom
	and $3
	jr z, .reject_triple_kick_sample
	dec a
	jr nz, .double_hit
	ld a, 1
	ld [bc], a
	jr .done_loop
```

Here you can see it calls BattleRandom to generate a random number between 0 and 2. When endloop is called, it happens after a move has already hit once, so this is determining how many times it will loop back through the move effect commands (found in [data/moves/effects.asm](../blob/master/data/moves/effects.asm)). It if rolls a 0, then it immediately goes to the end of the function to print out text and end the move. If it rolls 1 or 2, it continues through the loop.

```diff
    .double_hit
	ld [de], a
	inc a
	ld [bc], a
	jr .loop_back_to_critical
```

When it continues, the amount rolled is stored in de, which acts as a counter for our loop. It also stores the loop count + 1 at bc, which ends up being used to print the number of times the move hit.

## 2. What we need to change

To change Triple Kick's effect, we need to do 3 things:
- Make it so that it always tries to hit 3 times
- Make each try pass an accuracy check
- Keep everything else working the same

## 3. Make Triple Kick always try to hit 3 times

Back in that first code block, we're going to remove the element of randomness that predetermines our kick count

```diff
	cp EFFECT_TRIPLE_KICK
	jr nz, .not_triple_kick
-   .reject_triple_kick_sample
-	call BattleRandom
-	and $3
-	jr z, .reject_triple_kick_sample
+	ld a, 2 ; number of times it will attempt to loop
+	ld [de], a
	dec a
-	jr nz, .double_hit
-	ld a, 1
-	ld [bc], a
-	jr .done_loop
+	ld [bc], a ; number of times we have already hit (1)
+	jp .checkhit
```

Now we always try to loop back through twice (remember that Triple Kick has already hit once if endloop gets called), and we store the current number of hits at the address store in bc. That last part is important because we'll have to increment the hit count every time we loop through so it remains correct. The original way only has to set & store it once because it's predetermined.

That's the first part done! The next part is more involved.

## 4. Make each loop pass an accuracy check to continue

In our first edit, we added the nonexistent label ".checkhit". Put it right over .loop_back_to_critical along with these lines:

```diff
+.checkhit
+	push bc ; only need to push bc since de is not used for the rest of EndLoop
+	call BattleCommand_CheckHit ; triple kick must pass accuracy check before looping
+	pop bc
+	cp 1
+	jr z, .done_loop
+	; fallthrough
```

Okay, here's the first part of our accuracy check. We need to remember the address stored in bc because checkhit will overwrite those registers. When a move misses, the a register is always set to 1, so we look for that when checkhit returns. If it misses, we immediately go to .done_loop to finish up. If not, we'll fall through into the looping logic.

We would be done here, but checkhit does something else that's really important. It sets the [wAttackMissed] flag when a move misses. That might sound fine because, well yeah, one of our hits missed. Don't we want it to be set? Well, what that flag being set actually tells the game is that your move never hit *at all*. Remember, no other move has to pass multiple accuracy checks, so it's assumed that when that flag is set, the attacker never landed their attack. Since Triple Kick's effect is new behavior, we need to adjust checkhit as well to account for it. Fortunately, there's already a section in it that looks for move effects.

```diff
.Miss:
; Keep the damage value intact if we're using (Hi) Jump Kick.
	ld a, BATTLE_VARS_MOVE_EFFECT
	call GetBattleVar
	cp EFFECT_JUMP_KICK
	jr z, .Missed
	call ResetDamage

.Missed:
	ld a, 1
	ld [wAttackMissed], a
	ret
```

At this point in the function, it already knows that the move is not an outlier with a special accuracy check (e.g. Thunder in the rain) and that the accuracy check failed. What it's doing here is checking if a Jump Kick move was used so it knows to skip ResetDamage since that value is needed to calculate recoil for the attacker. What we'll need to do here is:

1. Check if Triple Kick is being used
2. If so, check which hit attempt we're on (including the first one)
3. Don't set the [wAttackMissed] flag if we're past the first hit

Here's how we do that:

```diff
; Keep the damage value intact if we're using (Hi) Jump Kick.
	ld a, BATTLE_VARS_MOVE_EFFECT
	call GetBattleVar
+	cp EFFECT_TRIPLE_KICK
+	jr z, .handle_hits
	cp EFFECT_JUMP_KICK
	jr z, .Missed
+.zero_hits
	call ResetDamage

.Missed:
	ld a, 1
	ld [wAttackMissed], a
	ret

+.handle_hits
+	ld a, [wPlayerDamageTaken]
+	and a
+	jr z, .zero_hits ; triple kick missed the first hit, so carry on normally
+	call ResetDamage
+	ld a, 1
+	ret ; return without setting the wAttackMissed flag so game doesn't think we missed first hit
```

We check for Triple Kick and jump to a new section if it is. There, we check the address where the hit count is stored. If it's at 0, that means it hasn't hit yet, so checkhit can finish like normal. Otherwise, it calls ResetDamage and loads 1 into a without also setting the [wAttackMissed] flag. That way, it still communicates a miss when the call returns in endloop.

## 5. Make sure everything still works (it doesn't)

We already traced through endloop to see what would happen after the first kick hits, but what about when it loops back through on a subsequent hit?

```diff
	ld a, BATTLE_VARS_SUBSTATUS3
	call GetBattleVarAddr
	bit SUBSTATUS_IN_LOOP, [hl]
	jp nz, .in_loop
	set SUBSTATUS_IN_LOOP, [hl]
```

Well, after it gets the right address, but before it checks for the move effect, it checks to see if the move is currently in a loop. If it is, it jumps to .in_loop.

```diff
.in_loop
	ld a, [de]
	dec a
	ld [de], a
	jr nz, .loop_back_to_critical
.done_loop
```

It retrieves the loop counter, decrement it, and puts it back... but it loops back without passing our accuracy check, and if it hits zero, it won't print out the right number because we haven't updated it yet. It would be hard to fit all of what we need to do in this block, so let's make a new section and jump to it when Triple Kick loops through.

```diff
+.loop_triple_kick
+	ld a, [bc]
+	inc a
+	ld [bc], a
+	ld a, [de]
+	dec a
+	ld [de], a
+	jr z, .done_loop
.checkhit
	push bc ; only need to push bc since de is not used for the rest of EndLoop
	call BattleCommand_CheckHit ; triple kick must pass accuracy check before looping
	pop bc
	cp 1
	jr z, .done_loop
	; fallthrough
```
Now, the first thing it does when looping Triple Kick is incrementing the hit count. Then, it decrements the loop counter and goes to .done_loop when it hits 0 just like .in_loop. Otherwise, it falls through to our accuracy check. Now all we need to add is a check for if Triple Kick is being used after it determines that the move is currently looping.

```diff
.in_loop
+	ld a, BATTLE_VARS_MOVE_EFFECT
+	call GetBattleVar
+	cp EFFECT_TRIPLE_KICK
+	jr z, .loop_triple_kick
	ld a, [de]
	dec a
	ld [de], a
.done_loop
```

And that's it! Now, Triple Kick has a much better chance at hitting.

```diff
BattleCommand_FailureText:
...
	cp EFFECT_MULTI_HIT
	jr z, .multihit
	cp EFFECT_DOUBLE_HIT
	jr z, .multihit
	cp EFFECT_POISON_MULTI_HIT
	jr z, .multihit
	cp EFFECT_BEAT_UP ; if you haven't already fixed this bug
	jr z, .multihit   ; add these 2 lines as well
+	cp EFFECT_TRIPLE_KICK
+	jr z, .multihit
	jp EndMoveEffect

.multihit
	call BattleCommand_RaiseSub
	jp EndMoveEffect
```

As a bonus, don't forget to fix the bug where Triple Kick can fail to raise a substitute after hitting just like Beat Up. Discovered this while I was implementing the new behavior \:D

If you notice an oversight in the code or experience a glitch while playing, please let me know!
Discord: @ImJustHutch 