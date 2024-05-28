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

void applySkill (Character* player, Enemy* enemy, int playerSkillIdx, int pcSkillIdx, int turnIdx)

    if (turnIdx == 1) // players turn
    {
        // update points after player applies a skill
        if (strcmp(player->skills[playerSkillIdx].type, "Direct attack") == 0)
        {
            // if it is a direct attack, we update enemy's points
            enemy->hp += player->skills[playerSkillIdx].hp;
            enemy->atk += player->skills[playerSkillIdx].atk;
            enemy->def += player->skills[playerSkillIdx].def;
        }
        else if ((strcmp(player->skills[playerSkillIdx].type, "Temporary modifier") == 0) &&
            player->skills[playerSkillIdx].duration >0)
        {
            // if it is a temporary modifier, we update player's points
            player->atk += player->skills[playerSkillIdx].atk;
            player->def += player->skills[playerSkillIdx].def;
            player->hp += player->skills[playerSkillIdx].hp;
            player->skills[playerSkillIdx].duration--;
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

Variables Used and Their Purposes:

* playerSkillIdx: Index of the skill being used by the player.
* pcSkillIdx: Index of the skill being used by the enemy.
* turnIdx: Indicates whose turn it is (1 for player, 2 for enemy).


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
##

## Fight flow
##

## Scenario Graph
##

## Start and End Nodes
##

## Scenario Logic


***
***
What we have to write for each objective :
(Ikernote): No have falta todo hay objetivos queue son muy tontos y si lo queue see va a escribir es demasiado tonto o redundant no  hace falta .
 
·Description of how was implemented
·main characteristics of the data structures and algorithms implemented toward this objective and its behavior
 -Which variables were used and for which purpose?
 -What were the data structures chosen for this objective? What is their expected use?
 -What was the algorithm chosen for this objective? What is its expected behavior? What about its performance in terms of Big O?
 -What limitations does the algorithm have? What about its implementation?
 -What can be improved?
 -Time: Time required for developing this objective
 -Location: What code line and which file does this implementation belong to?
