# Generator

KubeLoader provides two generators for creating ContentPacks (folder format) and ContentPack Mods (JAR format).

## PackGen Generator

Creating a new ContentPack requires writing PackMetaData:

### Creating Metadata

You can use the `createMetaData` method provided by PackGen to create metadata:
```javascript
let metaData = PackGen.createMetaData("generator").build()
```

You can use method chaining to gradually add metadata, as shown below:
```javascript
let metaData = PackGen.createMetaData("generator")
                .withAuthors(["WhiseNT"])
                .withName("Test Name")
                .withVersion("1.0.0")
                .withDescription("This is a test MetaData")
                .build()
```

#### Metadata Fields

| Field Name    | Type     | Required | Default Value | Description | Example |
|---------------|----------|----------|---------------|-------------|---------|
| id            | String   | ✅       | -             | Unique identifier for the content pack, following modid-like naming conventions | "my_content_pack" |
| name          | String   | ❌       | -             | Display name of the content pack | "My Content Pack" |
| description   | String   | ❌       | -             | Detailed description of the content pack | "This is a sample content pack" |
| version       | String   | ❌       | -             | Version number, following semantic versioning | "1.0.0", "2.3.0-beta" |
| authors       | String[] | ❌       | []            | List of authors | ["Author A", "Author B"] |

### Creating Dependency Data

Dependency data within the metadata can be created using `createDependency`, as follows:
```javascript
let dependency = PackGen.createDependency('required', "kubejs")
                        .withSource('mod')
                        .withVersionRange("*")
                        .build()
```

#### Dependency Data Fields

Refer to the Content Pack section.

### Generating Content Pack

After completing the metadata, you can use the command to generate the content pack (existing metadata will appear in the command):
```
/kl pack <packid>
```
The generated path is: `/kubejs/contentpacks/...`

## ModGen Generator

Creating a new ContentPack Mod requires writing PackModInfo:

### Creating ModDependency (Optional)

Before creating PackModInfo, we can create ModDependency to provide prerequisite mod information.

However, ModDependency is not strictly necessary, as dependencies can also be written in PackMetaData.

Create dependency information for the content pack mod using the `createModDependency` method of ModGen:
```javascript
ModGen.createModDependency("kubeloader").build()
```

You can use method chaining to gradually add dependency information, as shown below:
```javascript
let modDependency = ModGen
        .createModDependency("kubeloader")
        .withMandatory(true)
        .withOrdering("AFTER")
        .withSide("BOTH")
        .withVersionRange("[0.0.6,)")
        .build()
```

#### Mod Dependency Data Fields

Refer to the Content Pack section.

### Creating PackModInfo

Create `mods.toml` data for the content pack mod using the `createModInfo` method of ModGen:
```javascript
ModGen.createModInfo("examplemod").build()
```

You can use method chaining to gradually add metadata, as shown below:
```javascript
let packModInfo = ModGen
    .createModInfo("examplemod")
    .fromMetaData()
    .withName("ExampleMod")
    .withForgeVersion("[47,)")
    .withMcVersion("1.20.1")
    .withDescription("This is a test Mod")
    .withAuthors(["WhiseNT"])
    .withModDependencies([modDependency])
    .build()
```

#### Mod Information Fields

| Field Name       | Type           | Required | Default Value | Description | Example |
|------------------|----------------|----------|---------------|-------------|---------|
| modId            | String         | ✅       | -             | Unique identifier for the mod | "example_mod" |
| name             | String         | ❌       | modId         | Display name of the mod | "Example Mod" |
| description      | String         | ❌       | -             | Detailed description of the mod | "This is a content pack mod" |
| version          | String         | ❌       | "1.0.0"       | Version number of the mod | "1.2.3" |
| authors          | String[]       | ❌       | []            | List of authors | ["Author A", "Author B"] |
| forgeVersion     | String         | ❌       | -             | Forge version requirement | "[47,)" |
| mcVersion        | String         | ❌       | -             | Minecraft version | "1.20.1" |
| modDependencies  | ModDependency[]| ❌       | []            | List of mod dependencies | - |

### Generating Mod

After completing the ModInfo, you can use the command to generate the mod (existing modInfo will appear in the command):
```
/kl mod <modid>
```
The generated target location is: `/local/kubejs/export/....`

## Quick Generation

If you want to skip writing metadata and dependency data (perhaps you only need to perform testing), you can use the quick generation methods provided by PackGen and ModGen:
```javascript
PackGen.fastGenerateContentPack("packId",["Dev"])
ModGen.fastGenerateMod("packid")
```