The main class that controls the game.

_map{_
* _table : [ ][ ]Int_ `// 2D table with integeer values( 1, 2, 3 for characters , -1, -2, -3 for powerups and 0 - free cell)`
* _lines : Int_ `// number of rows`
* _columns: Int_ `// number of columns`

_}_

`void create(agent** arrayOfAgents, powerups** arrayOfPowerups, const int numberOfAgents, const int numberOfPowerups{`

               // This metod creates the map, randomly distributing a given number of Agents and Powerups.
              // It also retains Agents that were created into an arrayOfAgents and Powerups in an arrayOfPowerups. 

`}`

`void simulateRound(agent **vectorAgenti, powerups **vectorItems, const int nrAgents, const int nrItems, const int nrRound){`

              // Simulates a round of the game.`

`}`

`void simulate(const int nrAgents, const int nrItems){`

             // Simulates rounds of the game while at least one agent exist.
            // It uses a friend method named verifExist to determine that agents still exist on the map.
`}`

`std::pair<int, int> find(agent *other, const int ok){`

            // returns the new position of agent other based on his favorite targets
           // or a random one if it cannot find a target in a range of 2 units(cells).

`}`

`void afisare(agent **vectorAgents, powerups **vectorItems, const int nrAgents, const int nrItems, const int nrRound){`

           // prints the table in an user-friendly mode
          // H / F / A - powerups(helmet, food, aspirine)
         // T / CT / M - agents(terrorist , counter-terrorist, mercenary)
        // G - free cell

`}`

