**The class that stays at the base of the characters.**


**Agent** **{** 
        <p>1. _LifePoint_ : int</p>
        <p>2. _Defence_ : int</p>
        <p>3. _AttackPower_ : int</p>
        <p>4. _DeadOrAlive_ : boolean</p>
        <p>5. _position_ : pair<int,int></p>
      **}**


**_getters and setters for all the attributestes_**

`void receivingAttack(characterObject ob){`

       // method that set the DeadOrAlive(DOA) attribute after the battle with the character object ob

`}`

`void move(pair<int,int> newPosition){`

       // method that moves the character(sets the new position of the character) to a deterministic position based on its strategy

`}`

`void powerup(powerup powerup){`

       // method that increase character abilities with given powerup characteristics
`}`



