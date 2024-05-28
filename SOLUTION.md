

# System Architecture

## Diagram of the System Architecture

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167298958/0766a300-eb9c-479e-b69b-39bdec77e893)




## Description of the Main Blocks and Their Functionality

1. Main Modules

- game.c and game.h: These files contain the core game logic, including initialization, game loops, and scenario management.
- graph.c and graph.h: These files manage the graph data structure, representing the game world, including nodes (scenarios) and edges (paths).
- cJSON.c and cJSON.h: These files handle JSON parsing and serialization, crucial for loading and saving game states and configurations.
- initialization.c and initialization.h: Responsible for initializing game data from JSON files. This includes loading scenarios, characters, and enemies into memory.

Additional Modules

There are other supporting modules for specific functionalities like skill usage tracking, error logging, and more.

2. Core Functionalities

- Scenario Initialization
scenarioInit: Reads a JSON string, parses it, and initializes scenario data structures. Each scenario includes decisions, options, and associated narratives.

- Scenario Management

The game world is represented as a graph where nodes are scenarios and edges are paths between them.
Scenarios are loaded from a JSON file (scenarios.json) and parsed using the cJSON library.

- Character and Enemy Initialization

characterInit and enemyInit: These functions read JSON strings to initialize player characters and enemies, respectively. They extract attributes like health points, attack, defense, and skills.

- Game Loop

The main game loop in game.c handles player inputs, updates the game state, and triggers events based on player decisions. It ensures smooth progression through the game.

- Skill Usage Tracking

A dictionary-based system counts the usage of various skills, providing insights into player actions and skill effectiveness.

3. Inter-Module Communication

- Function Calls

Modules communicate through well-defined function calls. For instance, game logic functions call graph management functions to traverse scenarios.

- Data Structures

Shared data structures, like the graph representation of the game world and skill dictionaries, facilitate communication between modules.

- JSON Integration

JSON is used for configuration and state management, enabling easy loading and saving of game data.

- Extensibility

The modular design makes it easy to extend the game. New scenarios can be added to the JSON file, new skills can be defined in the skill dictionary, and additional game logic can be implemented without disrupting the existing structure.

4. Gameplay Flow

- Start and End Nodes

The game begins with a predefined start node (initial scenario) and progresses through player decisions towards an end node (final scenario), with each decision affecting subsequent encounters.

- Decision Impact

The decisions made in each scenario influence the enemies faced in future scenarios, adding a strategic layer to the game.

# Error Handling

- Validation and Checks

Functions include validation checks to ensure input parameters are valid. For instance, functions that handle file operations check if the file was opened successfully before proceeding.

- Return Value Checks

Many functions return status codes indicating success or failure. These return values are checked by the calling functions to handle errors appropriately. For example, if a function returns a null pointer or an error code, the program can take corrective actions or terminate gracefully.

- Assertions

In development or debugging phases, assertions (using macros like assert) are used to verify assumptions about the code. If an assertion fails, the program stops execution, providing insight into the erroneous state.

- Error Messages

When errors are detected, descriptive error messages are often printed to the standard error output. This helps in diagnosing issues during runtime by providing context about what went wrong.

- Graceful Exit

In critical failure scenarios, the code ensures that resources are properly released and the program exits gracefully, preventing resource leaks or corruption.

Overall, the error handling strategy is designed to catch errors early, provide meaningful diagnostics, and ensure the program can either recover from errors or exit cleanly.

# Data Model Design

## Diagram of Data Flow

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167298958/e7439aee-44bc-424e-8931-7580cfd4a87b)

## Description of Data Flow

External Datasets → Data Loading and Initialization → Gameplay Flow → Battle System → Graph Management → Game End

- Data Loading and Initialization

The game begins by loading external datasets, including scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets are read and processed to initialize various game elements such as scenario objects, enemy attributes, and player skills.

- Gameplay Flow

During gameplay, the player interacts with scenarios presented by the game. Depending on their choices, the game progresses either to the next scenario or to a battle sequence. The scenario manager ensures smooth transitions between scenarios.

- Battle System

In battle sequences, the game initializes combat with selected enemies and manages turn-based mechanics using a queue. Moves are executed for both players and enemies.

- Graph Management

Graph management plays a crucial role in tracking player progress and determining narrative paths based on their decisions. The scenario graph, maintained using an adjacency list or matrix, aids in navigating the game's storyline.

- Game End

After the game, final scenarios are identified, and outcomes are presented to the player, summarizing their journey and results.

# Dataset Description and Processing

## Description of the Datasets

- Main Datasets

The game utilizes three main datasets: scenarios_config.json, enemy_skills_test.json, and skills.json. These datasets contain information about game scenarios, enemy attributes, and player skills.

- Data Processing

During the initialization phase, these datasets are read and processed to create scenario objects, enemy instances, and define player skills. The datasets are parsed to extract relevant information, which is then used to populate game elements and initialize the game state.
