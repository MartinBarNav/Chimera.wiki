# What is Chimera?

### An Overview
Chimera is a modding API that enables users to create modified APKs for the game *Cell Lab* using Java instead of Smali patching. It abstracts Smali through the use of hooks, which are patched into the game at compile time and invoke methods written in Java. This approach allows modders to write patch logic in Java rather than directly modifying Smali bytecode, effectively 'outsourcing' patch logic.

## How Does It Work?
The core mechanism behind Chimera is an advanced use of Java reflection and compile-time modifications. The API utilizes Smali patches, primarily `invoke-static` instructions, to call methods that do not exist at patch time but will be available in the final compiled APK. This entire process is automated, requiring the modder only to implement the Java logic for these hooks.

### Hook Invocation and Vanilla Behavior
Chimera offers flexibility by ensuring that unimplemented hooks default to vanilla game behavior. This is achieved by having Smali hooks call methods responsible for checking if a mod implements a given hook while also handling obfuscated game classes, fields, and methods.

For example, when the challenge screen loads, the patched game logic invokes a method named `unlockChallengesHook(int challengeID)`. This method determines whether a challenge should be unlocked by returning `true` or `false`. Chimera runs through a list of installed mods, which it builds at compile time, and checks if any of them implement this hook. If a mod returns `false`, the game retains its original behavior. If `true`, the challenge is considered unlocked.

### Accessors
For more complex modifications where modders need to interact with game objects, Chimera introduces the concept of an `Accessor`. Instead of directly passing obfuscated game objects to modded hooks (which would be impractical for most users), Chimera provides an intermediary abstraction called an `Accessor`. 

Accessors act as interfaces to game objects, allowing modders to interact with game fields and methods without having to worry about obfuscation. Through an `Accessor`, a modder can modify field values or invoke methods relevant to the associated game object.

For example, if a modder whished to change the color of a given Cell, assuming they have a reference to a `CellAcessor` instance associated with that cell, they could access the field RGB color of that cell through a setter method `setColor()` which would in turn use java reflection to modify the real field whose obfuscated name the modder wouldn't have to know.
