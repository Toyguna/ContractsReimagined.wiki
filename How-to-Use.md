# Configuring

Contracts: Reimagined consists of two config files located in ``addons/sourcemod/configs/ContractsReimagined``

## tasks.cfg
This cfg file is used to create tasks.

Syntax:
```
"Tasks"
{
    "kill_any_player" // Task ID
    {
        "display_name" "Kill any player" // Display name of Task

        "type" "Kill" // Type of task

        "details" {  // For detailed Task Detail & Task Type documentation, scroll down.
            "target" "Any" // Target's detail
            "as" "Any" // Client's detail
        }
    }

    "headshot_any_player"
    {
        "display_name" "Headshot any player"

        "type" "HeadshotKill"

        "details" {
            "target" "Any"
            "as" "Any"
        }
    }

    "kill_5_scouts"
    {
        "display_name" "Kill 5 Scout"

        "type" "Kill"

        "details" {
            "target" "TF2Scout" // target Scout class, only Scout kills will count!
            "as" "Any" // as any class
        }
    }
}
```

## contracts.cfg
This cfg file is used to create contracts.

Syntax:
```
"Contracts"
{
	"kill_5_players" // Contract Id
	{
		"display_name" "Kill 5 Players" // Display name of contract
		
		"tasks" // Tasks of contract
		{
			"kill_any_player" "2" // "Task Id" "Objective of task)"
			"headshot_any_player" "4"
		}
	}
}
```

NOTE: For configuring rewards, see extentions page.

## Task Types
More types will be added.

Generic Types:
* "Kill" -> Get a kill
* "HeadshotKill" -> Get a kill with headshot

TF2 Types:
* "TF2Uber" -> Uber a player
* "TF2Cap" -> Capture a point
* "TF2WinRound" -> Win a round
* "TF2WinMatch" -> Win a match
* "TF2CastSpell" -> Cast a spell
* "TF2KillBySpell" -> Get a kill with a spell

CS:GO Types:
* "CSPlant" -> Plant the bomb
* "CSDefuse" -> Defuse the bomb
* "CSWinRound" -> Win a round
* "CSWinMatch" -> Win a match
* "CSGrenadeKill" -> Get a kill with an HE Grenade
* "CSFireKill" -> Get a kill with a Molotov or an Incendiary Grenade
* "CSBombKill" -> Get a kill with the C4

## Task Details
More details for more customization will be added.

Generic Details:
* "Any" -> Any detail

TF2 Details:
* "TF2Scout" -> Scout class
* "TF2Soldier" -> Soldier class
* "TF2Pyro" -> Pyro class
* "TF2Demoman" -> Demoman class
* "TF2Heavy" -> Heavy class
* "TF2Engineer" -> Engineer class
* "TF2Medic" -> Medic class
* "TF2Sniper" -> Sniper class
* "TF2Spy" -> Spy class

CS:GO Details:
* "CSCounterTerrorist" -> CounterTerrorist team
* "CSTerrorist" -> Terrorist team