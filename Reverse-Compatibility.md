UdonPoints supports reverse compatibility with the UdonChips predecessor. This guide will explain how to enable support and link your UdonChips with a Points Behaviour.

## Installing UdonChips (the right way!)

To import UdonChips, simply [download their unitypackage](https://booth.pm/ja/items/3060394) and import it into your project under `Assets/UdonChips`.

> [!CAUTION]
>
> You **MUST** use the unitypackage and the folder **MUST** go under `Assets/UdonChips`. Using the package will not work, and UdonPoints is reliant on the UdonChips directory. Do not move the UdonChips directory **EVER!**

## Creating the Integration

Select your Manager and then you should see an UdonChips section appear. Under UdonChips, click `Enable UdonChips Integration`. Upon clicking, you should have your assembly recompile. Please wait as this may take a few minutes.

> [!WARNING]
>
> Please backup your files before continuing! This will rename directories and **delete files** (.meta files).

![dfjkdfgjk](https://github.com/user-attachments/assets/926cc2ba-b8e4-4587-8516-ed6e4b3fa190)

> [!NOTE]
>
> If you do not see the UdonChips section in your manager, that means it cannot find the UdonChips directory, or its Scripts directory. Please make sure that the following directories are valid.
> 
> + `Assets/UdonChips`
> + `Assets/UdonChips/00_UdonChips`
> + `Assets/UdonChips/00_UdonChips/SCRIPT`

## Setting Up

This section will teach you how to link your UdonChips integration with a specific Points Behaviour. To start, simply click `Setup UdonChips`, then select which Points Behaviour you'd like to use. In this example, I link it to our `coins` behaviour.

![hjbfhbjfdg](https://github.com/user-attachments/assets/d688150d-ed7d-4305-b146-ff2b3296c2eb)

If you need to change which Points Behaviour to use, simply click `Redo UdonChips`.

## Disabling UdonChips Integration

If you ever decide to no longer use UdonChips, disabling the integration is easy. First, **DO NOT DELETE ANYTHING!** This will break a lot! Select your manager, and click `Disable UdonChips Integration`. It will again rename directories and recompile the assemblies. From here, you may want to consider deleting your UdonChips GameObject; however, this step is not necessary unless you want to remove UdonChips. It is now safe to delete your UdonChips folder.

![jhbdfgbhjdgf](https://github.com/user-attachments/assets/95128044-85ea-40a7-a57b-9c63a66d01cd)

## Advanced

To go more in-depth on how this system works, here's a full explanation.

### Enabling Integration

First, we hide the `SCRIPTS` directory from Unity by renaming it to `.SCRIPTS` and deleting the associated `SCRIPTS.meta` file. Now the old `UdonChips` component won't compile, so now we set it so ours will.

To let our assembly know to load the new `UdonChips` component, we add the `REVERSE_UC` scripting definition. This will rename our UdonChips namespace from `UdonPoints.ReverseCompatibility` to `UCS`. Then, all of the previous `UdonChips` components will use our component.

### Disabling Integration

First, we reveal the `.SCRIPTS` directory to Unity by renaming it back to `SCRIPTS`. We let Unity generate a new .meta file for it again. We then remove our own `REVERSE_UC` scripting definition, which moves our `UdonChips` component back into the `UdonPoints.ReverseCompatibility` namespace. From here, with the original `UdonChips` component compiled, all the previous GameObjects will go back to their component.

### Switching BuildTargets

To make sure that the conversion to other BuildTargets work, we need to cache our current scripting definitions, since Unity doesn't provide a good API to add scripting definitions to inactive BuildTargets. To achieve this, we create a cache file called `sd.txt` in the root folder. This file is parsed line-by-line. These scripting definitions get applied to each BuildTarget when the manager is loaded or initialized (whichever comes first). This may cause errors when first switching to a new build target, but when compiled again (unfocus and focus Unity again), it will compile fine.