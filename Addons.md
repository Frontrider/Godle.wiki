Godle can manage addons for you, so keeping them up to date is not a problem. You also no longer need to commit them into git repositories, Godle can pull them automatically as you run the editor/the game.

# Settings
You can use the addon DSL to configure what addons you want to install, and from where.

```kotlin

configure<GodleExtension> {

    addons {
        //add a gitignore file into the addons folder, so it won't be committed into the repository.
        enableAddonsGitignore = true
        //when true, the addons folder will be cleaned, so it can be updated properly.
        clearAddonsBeforeInstall = false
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
            //the local filesystem, intended to test addons/use internal experimental addons.
            byFile("<Local file path>")

            //godle comes with an optional godot addon that can be used to run gradle tasks from within godot. 
            //https://github.com/Frontrider/Godle-Godot-Addon/
            godleAddon()
        }
    }
}

```

## Assetstore addons

The `byId` configuration installs them from the assetstore. 

The name is declared, because the assetstore ids are not human readable. It is NOT checked by the addon. It is there, so you can know what are you doing.

## URL addons

The `byURL` configuration downloads a zip file from an url, then extracts it as an addon.

The `copyspec` lets you select the needed folders by hand, the `isGitLike` flag tells Godle to treat it as a downloaded repository so you can use downloads from those.

Yes, this is what you use to pull an addon from Git repositories, there is no dedicated function. There are also no plans to provide one, as this method just works out of the box.

## File addons

The `byFile` configuration is to fill in for every case that can not be filled by the others.

Intended for some internal plugins that are not on servers, and to test addons from separate projects.

This is the one that you should avoid using, until you exhausted all your options, because nobody else will be able to pull your addons, unless you provide a gradle task for that yourself.