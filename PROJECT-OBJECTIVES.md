# Mandatory objectives 
## Entities and structs definitions
To achieve this objective we used structures for each one of the required aspects and arrays to handle strings. As an example here you have the structure we created to define the skills.


The enemy, Character, and skill structure use the **variables** name, Hp (Health Points), Atk (Attack), and def (defense), but in addition, the skill structure has duration (to handle temporary modifiers), type (Direct attack or temporary modifier), and a description.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/e7e7135c-dbe2-4e78-94fc-d81ca3402510)

The option structure has as **variables** response, narra_bf (narration before a battle), enemy_num, enemies (An enemy type variable), and a narra_bf (narration after a battle).

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/76cbc561-7f65-4323-9b6a-d224d45607f0)

The decision structure has question, options, and option_num as variables. 

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/32b344fb-e8b1-43b3-a79b-2d48d00ab353)

And finally, the scenario structure has name, description and decision as variables.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/03970de7-a74d-4428-8955-a8d7c59c0770)

Since we are just defining structs for the moment, the Big O complexity of this part of the code is O(1). The time required for developing this objective was approximately 2 hours. It can be found in the file names game.h in the lines 32 - 89.
## 
## Scenarios and narrative
To develop the central plot of the game, we divided the storyline into four main scenarios, each with its own narrative description and decision options for the player. The implementation was enhanced by a **desirable objective** to load game configurations from a JSON file, which included scenarios, enemies, questions, and options. 
In the following image you will see an example in our first scenario:

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/c32c0dd2-87eb-4a94-93d8-1ea753e4320e)

Data Structures Chosen and Their Expected Use:
* Structs: Already seen in the first objective, and used to define the various components of the game (scenarios, options, enemies, skills).
* JSON: Chosen for its simplicity and ease of use in representing hierarchical data structures. This format allows for straightforward initialization and updating of game configurations.

Big O Performance: 

* The time complexity for loading and parsing the JSON is O(n), where n is the size of the JSON file.

Time Required for Developing this Objective:

* The implementation of this objective took approximately between 10 and 12 hours, including:

1. Designing the JSON schema (4-5 hours approx.)
2. Coding the struct definitions and JSON parsing (3-4 hours approx.)
3. Testing and debugging (3 hours approx.)

Location in Code:

All the code related to this can be found in "scenario_config.json", "skills.json", and the structs in "game.h" (lines 34-90).
## 
## Interactive menu (UI)
The interactive menu allows the player to start a new game, configure their character, and test the skill selection system. The menu is implemented using a basic text-based interface. The initial setup involves reading character data from a JSON file, which includes initializing character attributes and their skills.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/69f3dcd9-f852-4c86-a335-23b8f06de57c)
![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/b835875d-6e8f-42f7-8d91-babe39e7796e)
![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/87bd3614-65ab-4768-a4a8-c152461c81a4)



Variables Used and Their Purposes:

* selec_charac: An integer variable used to store the selected character.
* jsonString: A string containing the JSON data read from the file.
* players: A pointer to an array of Character structs.
* num_characters: An integer holding the number of characters initialized from the JSON file.

Data Structures Chosen and Their Expected Use:

* Character Struct: Holds data for each game character, including their name, attributes (hp, atk, def), and skills.
* Skill Struct: Holds data for each skill, including name, description, type, duration, and attribute modifications (atk, hp, def).
* JSON: Used for storing and loading character configurations.

Big O Performance

* Menu Display: O(1) for displaying static text.
* JSON Parsing: O(n) where n is the number of characters and skills in the JSON file. Each character and their skills are processed linearly.

Location:

* In "main.c" (lines 8-14 and 124-143), line 6 of "initialization.h", and in the file "skills.json"

## 

## Skill System
The skill system was developed to define specific skills for both the player and the enemies. These abilities modify the HP, ATK, and DEF attributes of characters during fights. Skills are categorized into direct attacks and temporary modifiers, and they are defined in JSON files for easy configuration and loading.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/95a8568b-eeaa-4d68-8fd4-4757ce939c09)
![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/1a203d05-11ec-4a31-9d34-fd8e584c5db3)

This is the function to make character and enemy apply their skills and update their points
```
void applySkill (Character* player, Enemy* enemy, int playerSkillIdx, int pcSkillIdx, int turnIdx, Stack* stack, bool timeStrikeUsed)
{
    if (turnIdx == 1) // players turn
    {
        // update points after player applies a skill
        if (strcmp(player->skills[playerSkillIdx].type, "Direct attack") == 0)
        {
            push(stack, playerSkillIdx); // push the player's used skills into the stack
            if (timeStrikeUsed) // if it's a strike, double the power of skills
            {
            // if it is a direct attack, we update enemy's points
            enemy->hp += player->skills[playerSkillIdx].hp * 2;
            enemy->atk += player->skills[playerSkillIdx].atk * 2;
            enemy->def += player->skills[playerSkillIdx].def * 2;
            }
            else if (!timeStrikeUsed) // If it is not a strike use skills normally
            {
                // if it is a direct attack, we update enemy's points
                enemy->hp += player->skills[playerSkillIdx].hp;
                enemy->atk += player->skills[playerSkillIdx].atk;
                enemy->def += player->skills[playerSkillIdx].def;
            }
        }
        else if ((strcmp(player->skills[playerSkillIdx].type, "Temporary modifier") == 0) &&
            player->skills[playerSkillIdx].duration >0)
        {
            if (timeStrikeUsed)
            {      
            // if it is a temporary modifier, we update player's points
            player->atk += player->skills[playerSkillIdx].atk * 2;
            player->def += player->skills[playerSkillIdx].def * 2;
            player->hp += player->skills[playerSkillIdx].hp * 2;
            player->skills[playerSkillIdx].duration--;
            push(stack, playerSkillIdx);
            }
            else if(!timeStrikeUsed)
            {
                player->atk += player->skills[playerSkillIdx].atk;
                player->def += player->skills[playerSkillIdx].def;
                player->hp += player->skills[playerSkillIdx].hp;
                player->skills[playerSkillIdx].duration--;
                push(stack, playerSkillIdx);
            }
        }
    }
    else if (turnIdx == 2) // enemy's turn
    {
        // update points after enemy applies a skill
        if (strcmp(enemy->skills[pcSkillIdx].type, "Direct attack") == 0)
        {   
            // if it is a direct attack, we update player's points 
            player->atk += enemy->skills[pcSkillIdx].atk; 
            player->def += enemy->skills[pcSkillIdx].def;
            player->hp += enemy->skills[pcSkillIdx].hp;
        }
        else if (strcmp(enemy->skills[pcSkillIdx].type, "Temporary modifier") == 0 &&
            enemy->skills[pcSkillIdx].duration > 0)
        {
            // if it is a temporary modifier, we update enemy's points
            enemy->atk += enemy->skills[pcSkillIdx].atk;
            enemy->def += enemy->skills[pcSkillIdx].def;
            enemy->hp += enemy->skills[pcSkillIdx].hp;
            enemy->skills[pcSkillIdx].duration--; 
        }
    }
}
```
Variables Used and Their Purposes:

* playerSkillIdx: Index of the skill being used by the player.
* pcSkillIdx: Index of the skill being used by the enemy.
* turnIdx: Indicates whose turn it is (1 for player, 2 for enemy).
* stack: To push used skills in the stack
* timeStrikeUsed: A boolean argument to decide if it is a "Time Strike"


Big O Performance:

* Print Character Skills: O(n) where n is the maximum number of skills (MAX_SKILL) since each skill is checked and potentially printed.
* Apply Skill: O(1) since it directly accesses and modifies attributes based on the provided skill indices and type.

Time Required for Developing this Objective:

The implementation of this objective took approximately approximately at least 8 hours
* Defining skill structures and JSON schema (2 hours)
* Coding the skill application and printing functions (4 hours)
* Testing and debugging (1-2 hours)

Location in Code:

* In the JSON files "skills.json" and "scenario_config.json".
* The structures in "game.h"
* And the functions in "game.c"
##

## Queue-based turns
The queue-based turn system uses a queue data structure to manage and alternate the turns between the player and the enemy during combat. It is formed by the functions `queueInit (), isEmpty (Queue* q), enqueue (Queue* q, const char* name), enqueueTurns(Queue* q), printQueue(Queue* q), dequeue (Queue* q) and freeQueue(Queue* q)`. 

The algorithms used are:

* Queue Initialization: Allocates and initializes an empty queue.
* Enqueue: Adds a new entity ("player" or "enemy") to the end of the queue.
* Dequeue: Removes the entity at the front of the queue, representing the current turn.
* Enqueue Turns: Populates the queue with turns using a 50-50 probability for player and enemy turns.

These are the main variables and their purose:

* Queue `q`: Manages the sequence of turns.
* Node `newNode`: Represents an individual turn in the queue.
* String `player` and `enemy`: Indicate if it is "player" or "enemy" enqueued.
* Turn Index `turnIdx`: Indicates whose turn it is (player or enemy).

Data Structures Chosen and Expected Use :

* Queue: As we have seen in class it ensures a first-in-first-out (FIFO) order of turns, simulating a fair turn-based combat system in which who is enqueued first, who will be dequeued first.
* Node: Represents each turn in the queue with a link to the next node (Linked list).

Big O Performance:
* Initialization 𝑂(1)
* Enqueue 𝑂(1)
* Dequeue 𝑂(1)
* Enqueue turns 𝑂(𝑛), where 𝑛 is the number of turns (MAX_BATTLE_TURNS).

Development Time
* Time Required: Approximately 8 hours.

Code Location:
*  ` Game.c `.

##

## Fight flow
This function implements the turn-based combat system using a queue to manage turns and a stack to manage moves and skill indices. Since it is just a big function let's break down the main parts:

**_Note: The hash table used in this function is part of a desirable objective and will be discussed in detail later. For now, consider that it tracks skill usage during combat and is taken into account for performance and other aspects of the game._**

* Initialization

`printf("Player HP: %d, ATK: %d, DEF: %d\n", player.hp, player.atk, player.def);`

`printf("Enemy HP: %d, ATK: %d, DEF: %d\n", enemy.hp, enemy.atk, enemy.def);`

`printf("\n");`

`// stack`
`Stack* stack = stackInit();` 
`bool timeStrikeUsed = false;`
`int oneTimeStrike = 1;`
`int k = rand()%stack->size + 1; // random k-th move`
`int strikeSkillIdx = getKthMoveIndexFromTop(stack, k); // return the strike skill index`

1. Prints initial HP, ATK, and DEF of both player and enemy.
2. Initializes a stack to store moves and a hash table to track skill usage.
3. Determines a random skill.

* Combat Loop

The loop continues until the queue is empty. And on each iteration, the front of the queue is checked to determine whose turn it is.

`while (!isEmpty(q)) ... `

1. In the Player's Turn:

- Prompts the player to select a skill.
- Validates the player's selection ensuring it's a valid and available skill.
- Applies the selected skill and updates the skill usage count.

2. In the enemy's Turn:

* Randomly selects an available skill for the enemy.
* Applies the selected skill and updates the skill usage count.

3. At the end of the turn:

* Dequeues the turn from the queue.
* Prints updated HP, ATK, and DEF of both characters.
* Checks if the player or enemy has won the battle.`

        dequeue(q);
        printf("\n");
        printf("Player HP: %d, ATK: %d, DEF: %d\n", player.hp, player.atk, player.def);
        printf("Enemy HP: %d, ATK: %d, DEF: %d\n", enemy.hp, enemy.atk, enemy.def);
        printf("\n");

##

4. End of the combat

* If all turns are used without a decisive win, prompts a restart of the fight.

        if (result == 1) 
        {
            printSkillCounts(ht);
            freeHashTable(ht);
            return true; // return true if player wins      
        }
        // 
        else if(result == 0) 
        {
            printSkillCounts(ht);
            freeHashTable(ht);
            return false; // return false if player looses          
        }        
    }
    printSkillCounts(ht);
    freeHashTable(ht);
    printf("Fight turns are over, you need to restart the fight again\n");
    return false;

The stack implementation has been the following:
1. Initialize Stack: Creates a new stack and sets its top pointer to NULL.
2. Check if Stack is Empty: Returns true if the stack’s top pointer is NULL.
3. Push onto Stack: Adds a new node to the top of the stack, increasing its size.
4. Pop from Stack: Removes the top node from the stack, decreasing its size.
5. Get k-th Move from Top: Traverses the stack to find the k-th node from the top.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/e212df51-2525-4c99-9bca-8ec55da30524)

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/51d50b9c-a6a2-4345-835f-60eb8efb3e79)

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/44a97205-a8b5-457a-b884-83e8ec5005b9)

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/ec437744-19da-43e0-9fe7-aa234311d77f)

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/302ec882-a3d6-444b-87ec-63ba9f3b778c)

Big O Performance:

* STACK:
* Initialization and Checking Empty: Both are O(1).
* Push and Pop: Both are 0(1)
* Linear Search: O(k), where k is the position from the top. Since we have a small dataset, this is efficient

FUNCTION:
Queue Operations: O(1)
Combat Loop: The loop runs for each turn, so its complexity is O(n), where n is the number of turns.
Skill Selection and Application: For both the player and enemy, skill selection involves checking and validating skills, which is O(MAX_SKILL)
![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/b05c9ecf-e129-4049-a114-e67230cad660)



Development Time
* Time Required: Approximately 8-10 hours.

Code Location:
*The code can be found in game.c from lines 28 to 510. (code from Stack, queue, hashtable, and fightflow implementation ).
##

## Scenario Graph
This objective involves using a graph data structure to connect various scenarios in the game. Each node in the graph represents a scenario, and edges between nodes indicate possible routes a player can take upon winning all battles in a scenario.

Due to this section length limitation, we can not explain with details the whole code but we an break it down a little bit.

Structures needed to implement the objective:

`typedef struct SNode {`

   `Scenario scenario;`

    `struct SNode* adjacent[MAX_SCENARIOS-1];`

    `int num_adjacent;`

`}SN;`


`typedef struct graph {`

   ` SN nodes[MAX_SCENARIOS];`

    `int num_nodes;`

`}Graph;`

The main 4 parts of this objective implementation are these functions:
1. Graph Initialization: Dedicated to creating a new graph, allocating space, and setting the number of nodes (future scenarios) to 0.
2. Add Scenario: Insert a scenario node into the graph.
3. Add Edges: Create directed edges between scenarios.
4. Navigate Scenarios: Traverse scenarios based on the player's progress.

Big O performance:

* Graph Initialization: O(1) - Constant time complexity for initializing the graph.
* Add Scenario: O(1) - Constant time complexity for adding a scenario.
* Add Edges: O(1) - Constant time complexity for adding an edge between two scenarios.
* Navigate Scenarios: O(V + E) - Linear time complexity, where V is the number of vertices (scenarios) and E is the number of edges (connections between scenarios).

Development Time:

* Approximately 12-14 hours for full implementation and testing.

Location:

* All the code from files `graph.c` and `graph.h` is dedicated to this objective.
##


## Start and End Nodes
The goal of this implementation is to establish the start and end nodes for the game scenarios and mark the path the player must follow to complete the story. This involves initializing a graph of scenarios, setting up the paths between them, and integrating this into the main game loop where the player navigates through the scenarios.

`for (int i = 0; i < num_scenarios; i++) `
    {
        addScenario(graph, scenarios[i]);
    }

    int path01[] ={START_NODE_IDX, 1};  // S1 - S2, S1 is the start node
    int path02[] = {START_NODE_IDX, 2};
    int path03[] ={1, 2};   // S2-S3
    int path04[] ={2, 1};   // S3-S2
    int path05[] ={1, END_NODE_IX}; // S2 -S4, S4 is the end node
    int path06[] ={2, END_NODE_IX}; // S3 -S4
    addEdges(graph, path01[0], path01[1]);
    addEdges(graph, path02[0], path02[1]);
    addEdges(graph, path03[0], path03[1]);
    addEdges(graph, path04[0], path04[1]);
    addEdges(graph, path05[0], path05[1]);
    addEdges(graph, path06[0], path06[1]);

These arrays define the paths (edges) between scenarios (nodes) in the graph.
* path01: Represents a path from the start node (START_NODE_IDX) to scenario 1.
* path02: Represents a path from the start node (START_NODE_IDX) to scenario 2.
* path03: Represents a path from scenario 1 to scenario 2.
* path04: Represents a path from scenario 2 to scenario 1 (allows backtracking).
* path05: Represents a path from scenario 1 to the end node (END_NODE_IDX).
* path06: Represents a path from scenario 2 to the end node (END_NODE_IDX).

Big O Complexity:

* The loop runs num_scenarios times, and assuming addScenario operates in constant time O(1) for each addition, the time complexity is 
(n), where n is the number of scenarios. 

Development Time: 

* The estimated time required for developing this part of the code is around 4 hours, which includes implementing the scenario and edge addition and testing for correctness.

Code Location: 

* The implementation belongs to the main function, so in `main.c`. In lines 202 to 220.

##

## Scenario Logic
The function in charge of this objective is `makeDecision`. It is designed to handle the logic where a player's decision in a given scenario affects the enemies they will face. This function takes in the game graph, the current scenario index, and the decision index made by the player. Based on the decision, it retrieves the appropriate set of enemies for that scenario and prints their details.
Algorithm's Performance

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/0910e383-e6e4-4d60-b025-69c09ba35f1a)

Time Complexity:

* Validating the decision index: O(1)
* Retrieving and printing enemies: O(n), where n is the number of enemies (bounded by MAX_ENEMIES).
* Overall: O(n)

Location:

* In the graph.c file between lines 244 and 261.

***
***
# Desirable objectives 
## JSON related objectives
* Load game configuration (scenarios, enemies, questions, options) from a text file or JSON
* Load the skills from a text file or JSON

In the following image, you will be able to see a fragment of our `scenario_config.json` file. It contains an example of how we implemented the enemies,  enemy skills, decisions, options, and even scenario configurations in JSON. It was quite a challenge for us since this has been our first time using this format.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/750c6e26-092f-45cd-be9e-93314039dbf3)

Location:
Files `scenario_config.json` and `skills.json` 

##

## Dict-based system to count usage of skills.
The goal is to implement a system that tracks the usage of various skills during a fight between a player and an enemy. The system uses a hash table to maintain counts of each skill used by both the player and the enemy. And the final purpose is to print the total skills used. 

1. Initialization of hashtable

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/30b1b2bf-7947-4edb-bfda-06488af631f8)

2. Function to create the hashvalue

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/a4aae278-bce1-4885-9312-80b908ebee94)

This function is a variation of the well-known function "shift-and-add".

3. Function in charge of counting the usage of skills

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/99e53c5c-6454-43e1-ac6e-a3b4a3c86ea8)

* The function traverses the linked list at the given index to search for the skill name.
* If the skill is found `(strcmp(entry->skillName, skillName) == 0)`, its count is incremented by one, and the function returns.
* If the skill is not found in the linked list, a new node is created using malloc.
* The skill name is copied to the new node, and its count is set to 1.
* The next pointer of the new node is set to NULL.

4. Function to print the skills

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/6fa0093b-49de-4908-948e-254557943395)

5. We free the allocated memory.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/260a2ef3-2884-43fa-ae8d-7da6616a4346)

Big O Performance:
* The Hash function has O(n) complexity, where n is the length of the sill name.
* Increment Skill Count has O(1).
* Free hash table has O(n) complexity, being n the entries that are not NULL. 

Location¨
* In lines 450 to 535 of `game.c`.

##
## Test related objectives

All tests can be found in the file `tests.c`. In the following image, the test01 can be seen. It tests loading the character's data.

![image](https://github.com/shaoyazhang/EDA-2-PROJECT/assets/167549838/f6781836-5b09-4a07-8bec-4327e6c65ac3)

We have a total of 8 tests:

1. test for loading characters' data.
2. test for loading scenarios' data.
3. test for the queue. 
4. test for stack.
5. test for queue turn && fight flow
6. test for enemies' data (This function has been merged to scenarioInit()).
7. test for the graph.
8. test for scenarios navigation.

***
***
