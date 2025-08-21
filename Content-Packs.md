# Content Packs

A content pack can be thought of as an all-in-one combination of a script pack, a resource pack, and a data pack.

It can be recognized and loaded by KubeLoader, which relies on its metadata to perform dependency checks and other operations.

## Content Pack Structure

### 1. Folder Structure

```
[Custom Name]/
    ├── server_scripts/    # Server-side scripts
    ├── client_scripts/    # Client-side scripts
    ├── startup_scripts/   # Startup scripts
    ├── assets/            # Resource files
    ├── data/              # Data files
    └── contentpacks.json   # PackMetaData file (required)
```

### 2. ZIP Archive Structure

```
[Custom Name].zip
     ├── ...        # Same folder structure as above
     └── contentpacks.json
```

### 3. Mod Structure

```
Resources
    ├── assets/
    ├── data/
    └── contentpacks/        # Inside the mod's Resources folder
            ├── server_scripts/    # Server-side scripts
            ├── client_scripts/    # Client-side scripts
            ├── startup_scripts/   # Startup scripts
            └── contentpacks.json 
```

## Content Pack Metadata (PackMetaData)

### Overview

PackMetaData is a structured JSON format that describes the metadata of a content pack, used to define basic information about the pack, the list of authors, and dependencies on other packs. This format is primarily used in package management systems for dependency resolution, version control, and load order management. It exists within the content pack as a file named `contentpacks.json`.

The metadata is stored in the content pack as `contentpacks.json` and serves a function similar to `mods.toml`.

### Basic Structure

```json
{
  "id": "example-pack",
  "name": "Example Content Pack",
  "description": "An example content pack demonstrating metadata format",
  "version": "1.0.0",
  "authors": [
    "Alice",
    "Bob"
  ],
  "dependencies": [
    {
      "type": "REQUIRED",
      "id": "required-pack",
      "source": "PACK",
      "versionRange": "[1.0,2.0)",
      "reason": "Core functionality dependency",
      "ordering": "AFTER"
    }
  ]
}
```

### Basic Fields

| Field Name    | Type          | Required | Description |
|---------------|---------------|----------|-------------|
| id            | String        | √        | Unique identifier for the content pack, should follow naming rules similar to mod IDs. |
| name          | String        |          | Display name of the content pack |
| description   | String        |          | Detailed description of the content pack |
| version       | String        |          | Version number of the content pack, following semantic versioning (e.g., "1.0.0") |
| authors       | String Array  |          | List of authors of the content pack |
| dependencies  | Dependency Object Array | | List of dependencies for the content pack |

### Dependency Fields

Each dependency is an object containing the following fields:

| Field Name    | Type          | Required | Default Value | Description |
|---------------|---------------|----------|---------------|-------------|
| type          | String        | √        | -             | Dependency type, see Dependency Types |
| source        | String        |          | "PACK"        | Dependency source, "PACK" (content pack) or "MOD" (mod) |
| id            | String        | √        | -             | Unique identifier of the dependency |
| versionRange  | String        |          | -             | Version range specification, using Maven version range syntax |
| reason        | String        |          | -             | Description of the reason for the dependency |
| ordering      | String        |          | "NONE"        | Load order requirement, see Load Order |

## Enumeration Value Descriptions

### Dependency Types

| Value         | Description |
|---------------|-------------|
| REQUIRED      | Required dependency - loading will fail if missing |
| OPTIONAL      | Optional dependency - will not fail if missing, but participates in load order sorting |
| RECOMMENDED   | Recommended dependency - serves as a metadata hint only |
| DISCOURAGED   | Discouraged dependency - generates a warning when both are present |
| INCOMPATIBLE  | Incompatible dependency - loading will fail when both are present |

### Load Order

| Value         | Description |
|---------------|-------------|
| NONE          | No special load order requirement |
| BEFORE        | Current pack should load before the specified dependency |
| AFTER         | Current pack should load after the specified dependency |

### Version Range Syntax

Version ranges use the Maven version range specification:
* `"1.0"` - Exact version 1.0
* `"[1.0,2.0)"` - Versions from 1.0 (inclusive) to 2.0 (exclusive)
* `"(1.0,2.0]"` - Versions from 1.0 (exclusive) to 2.0 (inclusive)
* `"[1.0,)"` - Version 1.0 and above
* `"(,1.0]"` - Version 1.0 and below

## Example

```json
{
  "id": "fullpack",
  "name": "Full Feature Pack",
  "description": "A pack demonstrating all metadata features",
  "version": "2.3.0-beta",
  "authors": [
    "Developer Team",
    "Contributor"
  ],
  "dependencies": [
    {
      "type": "REQUIRED",
      "id": "example_core",
      "versionRange": "[2.0,3.0)",
      "ordering": "AFTER"
    },
    {
      "type": "OPTIONAL",
      "id": "example_optional",
      "versionRange": "[1.1,2.0)",
      "reason": "Enhanced features"
    },
    {
      "type": "INCOMPATIBLE",
      "id": "examplemod",
      "source": "MOD"
    }
  ]
}
```