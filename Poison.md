Poison is a damage-over-time debuff with the Physical and Duration tags. It works by dealing damage based on a special stacking mechanism.

When you apply Poison, it will apply a certain amount of stacks. These stacks will tick periodically (1200ms as of v0.8.2), dealing damage equal to the stack amount, then half the stacks will fall off. This process repeats every tick until the damage drops under 4%, at which point the debuff wears off.

For example, if Poison Fang applies 50% damage, the ticks will deal 50%, 25%, 12.5%, 6.25%, 3.125% and then wear off. This makes poison damage very efficient if stacked, but takes a long time to deal its full damage.