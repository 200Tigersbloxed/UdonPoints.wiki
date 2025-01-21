## Terminology

UdonPoints uses a lot of internal terminology to navigate through its long names. This document prepares you for the references ahead so you know exactly what everything means.

### Behaviours

Behaviours are components that can be enabled or disabled. They are an [integral part](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Behaviour.html) of Unity and UdonSharp. Almost every class is designed as Object-Oriented with components.

### UdonPointsBehaviour

Also commonly referred to as "Points Behaviours" or just "Behaviours" throughout the documentation. These components store all points information locally.

### UdonPointsNetworkBehaviour

Sometimes referred to as "Networkers," these components handle networking all UdonPointsBehaviour from all players across the network.

### UdonPointsManager

Referred to as a "Manager," this component handles all UdonPointsBehaviours and UdonPointsNetworkBehaviours and also unifies logging and provides a [public API](https://github.com/200Tigersbloxed/UdonPoints/wiki/Developer-API).

### (Interact)PointsApplicator

The InteractPointsApplicator and PointsApplicator are a provided example which allows users to quickly create working points systems without scripting. These are commonly referred to as "Applicators." Read more about Applicators [here](https://github.com/200Tigersbloxed/UdonPoints/wiki/Applicators).

### Points/Money

Points and Money describe the amount of points a player has, associated with an UdonPointsBehaviour. The two terms are both interchangeable. See the Design section for more information.

## Design

UdonPoints has some very specific design choices that also link to the terminology.

### Usage of Decimals

UdonPoints is decimal based, which gives values a range from ±1.0 x 10^-28 to ±7.9228 x 10^28. While this is the smallest value, it is also the most valid for our design which is... money! Even Microsoft themselves say this

> Such numbers are commonly used in financial applications, for currency amounts (for example, $1.00), interest rates (for example, 2.625%), and so forth. Even numbers that are precise to only one decimal digit are handled more accurately by the decimal type: 0.1, for example, can be exactly represented by a decimal instance, while there's no double or float instance that exactly represents 0.1.

You can read more about decimals [here](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types)

This exact reason makes decimals perfect for all users who decide to use UdonPoints.

### Money? Points? What is it?

While UdonPoints was designed entirely around money, because of its predecessor UdonChips, it has shown multiple other use-cases. So while we do reference Money throughout the code and API, it is still a valid application for a points system or a health system.