## About
In order to cut down on file paths and names manually being defined in code, OpenSuspect uses a Resource Loader to get files within a specified directory.

This allows for some helpful shortcuts, such as getting a list of color maps in a directory, then applying them to shaders with a matching name. However, this system does make naming important; if you want to pair right and left legs with the pants texture, or a color map to a shader, they need to have corresponding names.

The Resource Loader will always strip any special characters out of a file name (characters that aren't a letter, number or underscore), and replace them with an underscore. However, special characters should never be in our file names to begin with.

To call the Resource Loader, first the autoload needs to be added as a variable in the current script:  
`onready var Resources = get_node("/root/Resources")`

A dictionary of folder paths will need to be created, namespacing the folder paths. Conventionally, the namespace uses titlecase.
```
var directories: Dictionary = {
   "Clothes": "res://game/character/assets/textures/clothes",
   "Pants": "res://game/character/assets/textures/pants"
}
```

An array of file extensions also needs to be defined. Files that don't have one of these defined extensions are ignored.  
`var types: PoolStringArray = [".png",".svg"]`

The examples in the following sections will use the following variables:
```
var directories: Dictionary = {
     "Folder 1": "res://folders/folder1",
     "Folder 2": "res://folders/folder2"
}

var types: PoolStringArray = [".png"]
```

## Functions
### list(directories: Dictionary, types: PoolStringArray) -> Dictionary
Returns a dictionary of all the files in all the given directories, matching the file extensions.

EXAMPLE:
```
list(directories: Dictionary, types: PoolStringArray) -> Dictionary
>
{
  "Folder 1":{
     "file_1":"res://folders/folder1/file_1.png",
     "file_2":"res://folders/folder1/file_2.png"
  },
  "Folder 2":{
     "file_a":"res://folders/folder2/file_a.png",
     "file_b":"res://folders/folder2/file_b.png"
  }
}
```
As shown in the example above, each file is kept under it's directory's namespace, eg. "Folder 1", which was defined in "directories". It is then stored as a key/value pair, where the key is a formatted string, made from stripping the file name of special characters, and the value is the full path to the file.

### getPath(resource: String, namespace: String, directories: Dictionary, types: PoolStringArray) -> String
Returns a the path of the given resource, as a string.
The "resource" variable is actually passed through the same string cleaning function used to in the list function.

EXAMPLE:
```
Resources.getPath("file_a", "Folder 2", directories, extensions)
> "res://folders/folder2/file_a.png"
```

### getRandom(namespace: String, directories: Dictionary, types: PoolStringArray) -> Dictionary
Returns a dictionary with a random file from within the given namespace's directory.

EXAMPLE:
```
Resources.getRandom("Folder 1", directories, types)
> {"file_2":"res://folders/folder1/file_2.png"}
```

### getRandomOfEach(directories: Dictionary, types: PoolStringArray) -> Dictionary
Returns a dictionary with a random file from within each namespace's directory.

EXAMPLE:
```
Resources.getRandomOfEach(directories, types)
> 
{
  "Folder 1": {
  "file_2":"res://folders/folder1/file_2.png"
  },
  "Folder 2": {
  "file_a":"res://folders/folder2/file_a.png"
  }
}
```