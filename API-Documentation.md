# Natives

```php
public bool Contracts_ClientHasContract(int client)
```
Check if client has an active contract.
- Parameters:
    - ``client`` - Client index
- Returns: true if client has an active contract, false otherwise

```php
public bool Contracts_GetClientContract(int client, any[] buffer, int size)
```
Get a player's contract.
- Parameters:
    - ``client`` - Client index
    - ``buffer`` - Buffer to store contract
    - ``size`` - Size of buffer
- Returns: true on success, false otherwise

```php
public bool Contracts_SetClientContract(int client, any[] buffer, int size)
```
Set a player's contract.
- Parameters:
    - ``client`` - Client index
    - ``buffer`` - Contract
    - ``size`` - Size of contract
- Returns: true on success, false otherwise

```php
public bool Contracts_RemoveClientContract(int client)
```
Removes a player's contract.
- Parameters:
    - ``client`` - Client index
- Returns: false if client does not have contract

```php
public void Contracts_ProgressTask(int client, int amount, int task_index)
```
Progress a task by a specified amount.
- Parameters:
    - ``client`` - Client index
    - ``amount`` - Amount to progress
    - ``task_index`` - Index of task in the contract

```php


# Forwards