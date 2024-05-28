

## System Architecture

1. Modular Design:

Main Modules:

- game.c and game.h: These files contain the core game logic, including initialization, game loops, and scenario management.

- graph.c and graph.h: These files manage the graph data structure, representing the game world, including nodes (scenarios) and edges (paths).

- cJSON.c and cJSON.h: These files handle JSON parsing and serialization, crucial for loading and saving game states and configurations.

- initialization.c and initialization.h: Responsible for initializing game data from JSON files. This includes loading scenarios, characters, and enemies into memory.

Additional Modules: There are other supporting modules for specific functionalities like skill usage tracking, error logging, and more.

2. Core Functionalities:

- Scenario Initialization: The scenarioInit function reads a JSON string, parses it, and initializes scenario data structures. Each scenario includes decisions, options, and associated narratives.

- Scenario Management: The game world is represented as a graph where nodes are scenarios and edges are paths between them. The scenarios are loaded from a JSON file (scenarios.json), and parsed using the cJSON library.

- Character and Enemy Initialization: The characterInit and enemyInit functions read JSON strings to initialize player characters and enemies, respectively. They extract attributes like health points, attack, defense, and skills.

- Game Loop: The main game loop in game.c handles player inputs, updates the game state, and triggers events based on player decisions. It ensures smooth progression through the game.

- Skill Usage Tracking: A dictionary-based system counts the usage of various skills, providing insights into player actions and skill effectiveness.

3. Inter-Module Communication:

- Function Calls: Modules communicate through well-defined function calls. For instance, game logic functions call graph management functions to traverse scenarios.

- Data Structures: Shared data structures, like the graph representation of the game world and skill dictionaries, facilitate communication between modules.

- JSON Integration: JSON is used for configuration and state management, enabling easy loading and saving of game data.

4. Error Handling and Robustness:

- Validation and Checks: Input validation, return value checks, and assertions ensure robustness.

- Resource Management: Functions are designed to manage resources carefully, ensuring memory is allocated and freed appropriately, and file handles are closed after use.

5. Extensibility:

The modular design makes it easy to extend the game. New scenarios can be added to the JSON file, new skills can be defined in the skill dictionary, and additional game logic can be implemented without disrupting the existing structure.

6. Gameplay Flow:

- Start and End Nodes: The game begins with a predefined start node (initial scenario) and progresses through player decisions towards an end node (final scenario), with each decision affecting subsequent encounters.

- Decision Impact: The decisions made in each scenario influence the enemies faced in future scenarios, adding a strategic layer to the game.

In summary, the system architecture leverages modular design, robust error handling, and extensible structures to create a flexible and maintainable game framework. The use of JSON for configuration and state management, combined with a graph-based world representation, allows for dynamic gameplay and easy content updates.

## Error Handling 

1. Validation Checks: Functions often include validation checks to ensure input parameters are valid. For instance, functions that handle file operations check if the file was opened successfully before proceeding.

2. Return Value Checks: Many functions return status codes indicating success or failure. These return values are checked by the calling functions to handle errors appropriately. For example, if a function returns a null pointer or an error code, the program can take corrective actions or terminate gracefully.

3. Assertions: In development or debugging phases, assertions (using macros like assert) are used to verify assumptions about the code. If an assertion fails, the program stops execution, providing insight into the erroneous state.

4. Error Messages: When errors are detected, descriptive error messages are often printed to the standard error output. This helps in diagnosing issues during runtime by providing context about what went wrong.

5. Graceful Exit: In critical failure scenarios, the code ensures that resources are properly released and the program exits gracefully, preventing resource leaks or corruption.

Overall, the error handling strategy is designed to catch errors early, provide meaningful diagnostics, and ensure the program can either recover from errors or exit cleanly.

## Data model design 

External Datasets —> Data loading and initialization —> Gameplay Flow —> Battle system —> Graph Management —> Game end

The data model design for the game involves several key components interconnected through data flow. The process begins with the loading of external datasets, including scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets are read and processed to initialize various game elements such as scenario objects, enemy attributes, and player skills.

During gameplay, the player interacts with scenarios presented by the game. Depending on their choices, the game progresses either to the next scenario or to a battle sequence. The scenario manager ensures smooth transitions between scenarios.

In battle sequences, the game initializes combat with selected enemies and manages turn-based mechanics using a queue. Moves are executed for both players and enemies.

Graph management plays a crucial role in tracking player progress and determining narrative paths based on their decisions. The scenario graph, maintained using an adjacency list or matrix, aids in navigating the game's storyline.

After the game, final scenarios are identified, and outcomes are presented to the player, summarizing their journey and results.

## Dataset description and processing

The game utilizes three main datasets: scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets contain information about game scenarios, enemy attributes, and player skills, respectively. They are read and processed during the initialization phase to create scenario objects, and enemy instances, and define player skills. The datasets are parsed to extract relevant information, which is then used to populate game elements and initialize the game state.

