# Developer Guide

This guide will teach you everything you need to integrate your mod into EIV.

## Adding the depedency
```gradle
//Taken from https://support.modrinth.com/en/articles/8801191-modrinth-maven
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        forRepositories(fg.repository) // Only add this if you're using ForgeGradle, otherwise remove this line
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
	//For fabric
	modImplementation "maven.modrinth:eiv:${eiv_version}+${minecraft_version}"

	//For forge
	implementation "maven.modrinth:eiv:${eiv_version}+${minecraft_version}"
}
```

## Creating your mod's integration

Before you can implement your own recipes you first have to create an eiv-integration for your Mod.
This is done by creating a class implementing `IExtendedItemViewIntegration`:

```java
public class EivIntegration implements IExtendedItemViewIntegration {
    
    @Override
    public void onIntegrationInitialize() {
        
    }
    
}
```

Don't forget to add it as an entrypoint to your mod

### Fabric (fabric.mod.json)
```json
{
...,
	"entrypoints": {
    ...,
		"eiv": [
			"de.you.modid.eiv.EivIntegration"
		]
	},
...
}
```

### Forge (mods.toml) & NeoForge (neoforge.mods.toml)
```toml
# ...
eiv="de.you.modid.eiv.EivIntegration"
# ...
```