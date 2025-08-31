# Summary
Serializable properties are stored on file within the scene and at some point within prefabricated objects. These should also be setup such that the Tools pickup the data and allow for data entry without the need to modify files by hand.

# Creating a new type of Serializable Property
You may want to create a new type of serializable property as only the primitives needed at the time of game creation are currently added.

Somethings to consider:
1. Only ever add primitives or objects added from the FatedQuestLibraries location as these are included everywhere.
2. If a composite type is needed consider how this data is stored on the back end (the parsers will treat the data like new)
3. Everything must be able to be saved to and loaded from a file.

## Check List
If you just want to know how to create a new type, this is the complete checklist:
1. Add the type to the Superenum in `SerializableDataType` and regenerate the enum and the engine project.
2. Add the ability to parse the information in and out in `SuperGameEngine::SuperSerializableParser`
3. Make a Serializable Property which inherits from `BasicSerializableProperty`. Look at `TextSerializableProperty` for an example (the SuperGameEngine one).
4. Then for the Tools make a `ToolsSerializableProperty` look at `TextSerializableProperty`. This will contain how the Inspector will edit the property. (This will use the `BasicSerializableProperty`)
5. Add the `ToolsSerializableProperty` to this: `SerializablePropertyLoader::ToolsFromComponent` so that the Tools may create it correctly.

### 1. Add Type to SerializableDataType
To ensure the type can be created and matched it must be added to the enum. Find this enum: `SerializableDataType`.

You should edit the .superenum and then regenerate the enums with SuperGenerator. This is an example of this file:
```xml
<SuperEnum Type="Standard">
    <Header>
    #pragma once
    </Header>
    <Namespace Name="SuperGameEngine" />
    <EnumComment>
        The type of data to store.
    </EnumComment>
    <EnumName Name="SerializableDataType">
        <Unknown Value="-1" HideFromLists="true">
            Only used for unsuccessful parsing.
        </Unknown>
        <Text>
            A string of text.
        </Text>
        <Vector2F>
            A vector of two floats.
        </Vector2F>
    </EnumName>
</SuperEnum>
```

Tasks:

- [ ] Add a new enum value

### 2. Add the ability to parse to SuperSerializableParser
The parsing for the components is held within `SuperSerializableParser` this is separate from Asset parsing to allow for freer less restrictive parsing. At some point binary parsing will be added but for the development phase this is all which is required.

The parser requires three new methods:
1. Serialize - Take object data and transform it into document writable data
2. Parse - Take Document data and transform it into object data
3. ParseFromParent - Support this from the node which holds the property (a pass through method)
   i. This maybe replaced with a template in future, for now this is required.

