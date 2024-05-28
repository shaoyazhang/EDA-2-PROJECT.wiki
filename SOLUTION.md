[At most 1500 words]
This section should dive deep into the solution developed for this project. 


## System Architecture
## Error Handling 

## Data model design 

External Datasets —> Data loading and initialization —> Gameplay Flow —> Battle system —> Graph Management —> Game end

The data model design for the game involves several key components interconnected through data flow. The process begins with the loading of external datasets, including scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets are read and processed to initialize various game elements such as scenario objects, enemy attributes, and player skills.

During gameplay, the player interacts with scenarios presented by the game. Depending on their choices, the game progresses either to the next scenario or to a battle sequence. The scenario manager ensures smooth transitions between scenarios.

In battle sequences, the game initializes combat with selected enemies and manages turn-based mechanics using a queue. Moves are executed for both players and enemies.

Graph management plays a crucial role in tracking player progress and determining narrative paths based on their decisions. The scenario graph, maintained using an adjacency list or matrix, aids in navigating the game's storyline.

After the game, final scenarios are identified, and outcomes are presented to the player, summarizing their journey and results.

## Dataset description and processing

The game utilizes three main datasets: scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets contain information about game scenarios, enemy attributes, and player skills, respectively. They are read and processed during the initialization phase to create scenario objects, and enemy instances, and define player skills. The datasets are parsed to extract relevant information, which is then used to populate game elements and initialize the game state.

