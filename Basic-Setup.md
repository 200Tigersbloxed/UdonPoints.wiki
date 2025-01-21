Welcome to UdonPoints! This guide will show you how to easily get started with setting up your own points system.

## Getting Started

UdonPoints currently only supports unitypackage installs. You cannot manage this utility with a package manager.

1. Download the [latest release](https://github.com/200Tigersbloxed/UdonPoints/releases/latest/download/UdonPoints.unitypackage)
2. Import into your Unity Project

## Creating the Manager

Creating a manager is simple! Navigate to `Assets/UdonPoints` and you'll find a prefab named `UdonPointsManager.prefab`. Simply drag this prefab into your active scene. Once you have it placed in your scene, unpack the prefab completely and you will be able to utilize the features of the manager.

![hjbdfghjbd](https://github.com/user-attachments/assets/dad955c1-f4b1-42c2-83d3-eb11fb551c35)

## Creating a Points Behaviour

After you create your Manager, you're ready to create your points behaviour. This will allow you to manage and store your points values for all players.

In the manager, simply click `Create a new Points Behaviour`, then give it a **unique** name, a starting value, and whether or not to save data (persistence). Once you have configured the behaviour to your liking, click `Create`.

> [!CAUTION]
> 
> `Points Name` **MUST** be unique. They are an identifier for both the API and PlayerData.

![hbjdhjbdfg](https://github.com/user-attachments/assets/e2777c66-d0b5-47c9-ad6d-29754972844c)

In this example, we named our points behaviour `painPoints` which is going to be used to track a player's health.

To create another points behaviour, simply repeat the previous steps. For example, I created another points behaviour called `coins`. This will be used to track the player's money.

![hgjdfhbjgdf](https://github.com/user-attachments/assets/5bccd22c-7ed1-414f-9d11-4da9ee37dd7e)

## Setting up Networking

> [!IMPORTANT]
> 
> Due to Udon restrictions, each user must be dedicated one NetworkBehaviour (GameObject) to sync data properly. While UdonPoints tries to stay optimal with data transfer, it is still important for creators to reduce player counts to prevent high network consumption.

Networking Managers allows user values to sync over the network. While other players cannot directly effect the values of any Points Behaviour, they can at least read the values.

As a prerequisite, creators must know the maximum player count for their world. In the example below, we assume that the default 32 maximum will be how many players we expect at most.

> [!TIP]
>
> You can change the Sync Tolerance value to measure how much of a change is needed in values to push an update over the network.

![bhjfghbjdgf](https://github.com/user-attachments/assets/a872d5a2-0db0-4533-b4eb-1870b07447d2)

## Finishing Up

And there you have it! You have fully setup your Manager, Behaviour(s), and Networkers. With that setup you can now do all of the following:

+ Manage all Behaviours and their Points values
+ See all Points values across all connected players
+ Set Points values locally
+ Log all important information to Unity
  + This was automatically done for you!

As a quick note, you should always save whenever you edit any value in any UdonPoints component. They change more often than you think!