# Basic configuration

Godle first and foremost allows you to link the version of godot 

```kotlin

//use the named extension 
godle{
    
}
//configure by class
configure<GodleExtension>{
    addons {
        //add a gitignore file into the addons folder, so it won't be committed into the repository.
        enableAddonsGitignore = true
        
        //when true, the addons folder will be cleaned.
        clearAddonsBeforeInstall.set(true)
        
        install {
            //downloaded from the asset store
            byId("Metadata Inspector", 637)
            //downloaded from an url to a zip file
            byURL("https://github.com/Frontrider/Godot-Scene-Browser/archive/refs/heads/master.zip") {
                //zip files from git repos have a special structure that is handled by the plugin.
                //It will only copy whatever is inside the addons folder of the repository.
                isGitLike = true
                //a full copyspec is available for anything that needs more than that.
                copySpec
            }

            //godle comes with an optional godot addon that can be enabled. 
            //https://github.com/Frontrider/Godle-Godot-Addon/
            godleAddon()
        }
    }

    //creates a blank project in the godotRoot folder.
    createBlankProject = true
    //configure the godot version of your choice.
    version = `kotlin-jvm`("0.5.1-3.5.1")
    
    //alternative kotlin handle for groovy.
    version = kotlinJvm("0.5.1-3.5.1")
    //the kotlin compat's second argument can disable automatic JVM detection.
    //it will first check the current runtime's jvm (as in the JVM that runs gradle right now), then the environment.
    `asKotlin-jvm`("0.5.1-3.5.1",false) 
    asGodot("3.5.1") 
    asMono("3.5.1") 
    //the folder where the godot project is located.
    godotRoot.set(project.rootDir)
    //environment variables for godot
    env["my_key"] = "my_value"
    env("my_key","my_value")
}

```
