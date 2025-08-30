# Summary
Serializable properties are stored on file within the scene and at some point within prefabricated objects. These should also be setup such that the Tools pickup the data and allow for data entry without the need to modify files by hand.

# Creating a new type of Serializable Property
You may want to create a new type of serializable property as only the primitives needed at the time of game creation are currently added.

Somethings to consider:
1. Only ever add primitives or objects added from the FatedQuestLibraries location as these are included everywhere.
2. If a composite type is needed consider how this data is stored on the back end (the parsers will treat the data like new)
3. Everything must be able to be saved to and loaded from a file.

## 

1. Add the type to the Superenum in `SerializableDataType` and regenerate the enum and the engine project.
2. Add the ability to parse the information in and out in SuperGameEngine::SuperSerializableParser
3. Make a Serializable Property which inherits from `BasicSerializableProperty`. Look at `TextSerializableProperty` for an example (the SuperGameEngine one).
4. Then for the Tools make a ToolsSerializableProperty look at TextSerializableProperty. This will contain how the Inspector will edit the property. (This will use the BasicSerializableProperty)
5. Add the ToolsSerializableProperty to this: SerializablePropertyLoader::ToolsFromComponent so that the Tools may create it correctly.