Unlike Forge, Rift does not have an official Mod Development Kit, so to get started with Rift modding, you need to either clone a Rift mod's repository or create a `build.gradle` file from scratch. In case the latter, the file contents need to be: 

```gradle

buildscript {
    repositories {
        jcenter()
        maven { url 'https://www.dimdev.org/maven/' }
    }
    dependencies {
        classpath 'org.dimdev:ForgeGradle:2.3-SNAPSHOT'
    }
}

apply plugin: 'net.minecraftforge.gradle.tweaker-client'
apply plugin: 'java'

// group, version and archivesBaseName can be freely changed whenever you want

group 'com.yourname.tutorialmod'
version '1.0.0'
archivesBaseName = 'tutorialmod'

sourceCompatibility = 1.8
targetCompatibility = 1.8

repositories {
    mavenCentral()
    maven { url 'https://www.dimdev.org/maven/' }
}

dependencies {
    implementation 'org.dimdev:rift:1.0.4-65:dev'
}

minecraft {
    version = '1.13'
    mappings = 'snapshot_20180826'
    runDir = 'run'
    tweakClass = 'org.dimdev.riftloader.launch.RiftLoaderClientTweaker'
}

```

When whichever way you choose is done, open [IntelliJ](https://www.jetbrains.com/idea/download) (or whatever editor you use, but I recommend IntelliJ) and import the `build.gradle` to a project. When import is complete, run `setupDevWorkspace`. Because Rift doesn't have built-in testing environment (we'll come back to it later) you **don't need** to run `genIntellijRuns`, it'll just give you an error message. Then refresh the project by clicking the refresh icon in the Gradle tool window. 

Now you're ready to start modding! Create a JSON file named `riftmod.json` at `/src/main/resources/` (if there already is one, replace it by this one). 

```json 

{
  "id": "tutorialmod",
  "name": "TutorialMod",
  "authors": [
    "YourName"
  ],
  "listeners": [
    "com.yourname.tutorialmod.TutorialMod"
  ]
}

```

This will tell Rift some (currently unused) information about your mod. The important part of the file is `listeners`, as that tells Rift what Java files are actually part of the mod. You can also create a `pack.mcmeta` file, see [here](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack#pack_mcmeta) for syntax. 

Now, let's create the main class of the mod, `TutorialMod.java`, at `/src/main/java/com/yourname/tutorialmod/`. This is where we'll be writing the mod. 

```java

package com.yourname.tutorialmod;

public class TutorialMod {
    
}

```

The class is currently empty, but in the next chapter, we'll be adding our first item. 