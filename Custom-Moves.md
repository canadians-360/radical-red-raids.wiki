# Custom Moves

This datapack adds a few new moves from Radical Red. 
*Note: I won't be adding post game moves like `Black Hole` or `Draco Barrage` as they are absolutely busted in the context of Cobblemon.*

### Aqua Fang
The user bites the target with water-infused fangs. This may make the target flinch.

A physical Water-type move designed to provide reliable coverage for Pokémon with the Strong Jaw ability.

    Type: Water

    Category: Physical

    Base Power: 75

    Accuracy: 100%

    PP: 15 (Max 24)

    Effect: Has a 10% chance to flinch the target.

    Special Property: This is a "biting" move; its power is increased by 50% if the user has the Strong Jaw ability.

### Sonic Slash
The user slashes the target at high speed. The faster the user is compared to the target, the greater the move's power.

A high-speed Flying-type move where damage is calculated based on the user's Speed relative to the target.

    Type: Steel

    Category: Physical

    Base Power: Scales (Variable)

    Accuracy: 100%

    PP: 10 (Max 16)

    Effect: Deals more damage the faster the user is compared to the opponent.

    Scaling Formula: * 60 Battle Power if User Speed <2× Target Speed, Capped at 140 Battle Power

        80 BP if User Speed ≥2× Target Speed

        100 BP if User Speed ≥3× Target Speed

        120 BP if User Speed ≥4× Target Speed