# Natives

```php
native bool Contracts_ClientHasContract(int client)
```
Check if client has an active contract.
- Parameters:
    - ``client`` - Client index
- Returns: true if client has an active contract, false otherwise

```php
native bool Contracts_GetClientContract(int client, any[] buffer, int size)
```
Get a player's contract.
- Parameters:
    - ``client`` - Client index
    - ``buffer`` - Buffer to store contract
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise

```php
native bool Contracts_SetClientContract(int client, any[] buffer, int size)
```
Set a player's contract.
- Parameters:
    - ``client`` - Client index
    - ``buffer`` - Contract
    - ``size`` - Size of contract
- Returns: true on success, false otherwise

```php
native bool Contracts_RemoveClientContract(int client)
```
Removes a player's contract.
- Parameters:
    - ``client`` - Client index
- Returns: false if client does not have contract

```php
native void Contracts_ProgressTask(int client, int amount, int task_index)
```
Progress a task by a specified amount.
- Parameters:
    - ``client`` - Client index
    - ``amount`` - Amount to progress
    - ``task_index`` - Index of task in the contract

```php
native Contracts_TaskType Contracts_TaskTypeFromString(const char[] string, int size)
```
Converts string value to Contracts_TaskType.
- Parameters:
    - ``string`` - String value
    - ``size`` - Size of string
- Returns: Converted type; Type_Unknown if fails.

```php
native bool Contracts_StringFromTaskType(Contracts_TaskType type, const char[] buffer, int size)
```
Converts Contracts_TaskType value to string.
- Parameters:
    - ``type`` - Contracts_TaskType value
    - ``buffer`` - Buffer to store the string
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise

```php
native Contracts_TaskDetail Contracts_TaskDetailFromString(const char[] string, int size)
```
Converts string value to Contracts_Detail.
- Parameters:
    - ``string`` - String value
    - ``size`` - Size of string
- Returns: Converted detail; Detail_Unknown if fails.

```php
native bool Contracts_StringFromTaskDetail(Contracts_TaskDetail detail, const char[] buffer, int size)
```
Converts Contracts_TaskDetail value to string.
- Parameters:
    - ``detail`` - Contracts_TaskDetail value
    - ``buffer`` - Buffer to store the string
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise

```php
native bool Contracts_CreateTaskFromId(const char[] id, any[] buffer, int size)
```
Creates a task from given id.
- Parameters:
    - ``id`` - Id of task to create
    - ``buffer`` - Buffer to store task
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise

```php
native bool Contracts_CreateContractFromId(const char[] id, any[] buffer, int size)
```
Creates a contract from given id.
- Parameters:
    - ``id`` - Id of contract to create
    - ``buffer`` - Buffer to store contract
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise


# Forwards
```php
forward Contracts_OnContractCompletion(int client, const char[] contract_id)
```
Called when a client completes a contract **NOT when a player turns in their contract**.
- Parameters:
    - ``client`` - Index of client
    - ``contract_id`` - Id of contract

```php
forward Contracts_OnTaskCompletion(int client, const char[] task_id, int goal)
```
Called when a client completes a task.
- Parameters:
    - ``client`` - Index of client
    - ``task_id`` - Id of task
    - ``goal`` - Objective of task

```php
forward Contracts_OnContractTurnIn(int client, const char[] contract_id)
```
Called when a client turns in their contract
- Parameters:
    - ``client`` - Index of client
    - ``contract_id`` - Id of contract

# Enums
## Contracts_TaskType

Generic Types:
- ``Type_Unknown`` -> Unknown type
- ``Type_Kill`` -> Kill a player
- ``Type_Headshot`` -> Headshot a player

TF2 Types:
- ``Type_TF2Uber`` -> Uber a player
- ``Type_TF2Cap`` -> Capture a point
- ``Type_TF2WinRound`` -> Win a round
- ``Type_TF2WinMatch`` -> Win a match
- ``Type_TF2CastSpell`` -> Cast a spell
- ``Type_TF2KillBySpell`` -> Get a kill with a spell

CS:GO Types:
- ``Type_CSPlant`` -> Plant the bomb
- ``Type_CSDefuse`` -> Defuse the bomb
- ``Type_CSWinRound`` -> Win a round
- ``Type_CSWinMatch`` -> Win a match
- ``Type_CSGrenadeKill`` -> Get a kill with an HE Grenade
- ``Type_CSFireKill`` -> Get a kill with a Molotov or an Incendiary Grenade
- ``Type_CSBombKill`` -> Get a kill with C4

## Contracts_TaskDetail

Generic Details:
- ``Detail_Unknown`` -> Unknown detail
- ``Detail_Any`` -> Any detail

TF2 Details:
- ``Detail_TF2Scout`` -> Scout class
- ``Detail_TF2Soldier`` -> Soldier class
- ``Detail_TF2Pyro`` -> Pyro class
- ``Detail_TF2Demoman`` -> Demoman class
- ``Detail_TF2Heavy`` -> Heavy class
- ``Detail_TF2Engineer`` -> Engineer class
- ``Detail_TF2Medic`` -> Medic class
- ``Detail_TF2Sniper`` -> Sniper class
- ``Detail_TF2Spy`` -> Spy class

CS:GO Details:
- ``Detail_CSCounterTerrorist`` -> CounterTerrorist team
- ``Detail_CSTerrorist`` -> Terrorist team

# Enum Structs
```php
enum struct Contracts_Contract
```
- Properties:
    - ``id`` - Id of contract
    - ``name`` - Display name of contract
    - ``owner`` - Client index of owner (-1 means the struct is a template struct, do not modify unless you know what you are doing!)
    - ``tasks`` - An ArrayList handle containing the contract's tasks (Contracats_Task)

- Methods:
    - ``void Init()`` - Initializes the contract, not necessary unless created manually.
    - ``void AddTask(Contracts_Task task)`` - Add a task to the ArrayList
    - ``int GetCompletion()`` - Returns completion percentage of the contract
    - ``bool IsCompleted()``- Returns true if the contract is completed, false otherwise

```php
enum struct Contracts_Task
```
- Properties:
    - ``id`` - Id of task
    - ``name`` - Display name of task
    - ``goal`` - Objective of task
    - ``progres`` - Progress to objective
    - ``index`` - Index in contract (-1 means the sturct is a template struct, do not modify unless you know what you are doing!)
    - ``type`` - A Contracts_TaskType value storing the task's type
    - ``detail_as`` - A Contracts_TaskDetail value storing the task's "as" detail
    - ``detail_target`` - A Contracts_TaskDetail value storing the task's "target" detail

- Methods:
    - ``int GetCompletion()`` - Returns completion percentage of the task
    - ``bool IsCompleted()``- Returns true if the task is completed, false otherwise