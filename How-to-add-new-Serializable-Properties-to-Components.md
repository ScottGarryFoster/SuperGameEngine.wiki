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
   * This maybe replaced with a template in future, for now this is required. [[#196](https://github.com/ScottGarryFoster/SuperGameEngine/issues/196)]

**Serialize**

The goal of serialize is to end up with a writeable node for the document, it is used on save by the tools. You are responsible for the elements which identify the node and your elements. This is an example saving two floats:

```c++
std::shared_ptr<ModifiableNode> SuperSerializableParser::Serialize(
    const std::string& name,
    const FVector2F& value, 
    const FVector2F& defaultValue) const
{
    // Do not bother if value is default.
    if (value == defaultValue)
    {
        return {};
    }

    auto node = std::make_shared<ModifiableNode>();
    node->SetName("Property");

    auto componentAttributes = std::vector<std::shared_ptr<StoredDocumentAttribute>>();
    {
        auto attribute = std::make_shared<ModifiableAttribute>
            ("Name", name);
        componentAttributes.emplace_back(attribute);
    }
    {
        auto attribute = std::make_shared<ModifiableAttribute>
            ("X", std::to_string(value.GetX()));
        componentAttributes.emplace_back(attribute);
    }
    {
        auto attribute = std::make_shared<ModifiableAttribute>
            ("Y", std::to_string(value.GetY()));
        componentAttributes.emplace_back(attribute);
    }

    node->SetAttributes(componentAttributes);

    return node;
}
```

Note two things about this implementation:
1. You are provided a default value
2. We do not write anything if the value is default.
3. We can use: FloatingPointHelpers::RemoveUnneededZeros for floats and doubles to clean documentation up if we would like a number say 1.01000 to be stored as 1.01 which makes debugging easier.
   * The section: `std::to_string(value.GetY())` becomes `FloatingPointHelpers::RemoveUnneededZeros(value.GetY())`

**Parse**

The goal of parse is to take the document loaded and turn this back into an object. By time the parse method is called the name is already correct or rather you do not care about it, the name is only relevant when searching where to parse. You are provided a default which is used in the event of any errors.

```c++
FVector2F SuperSerializableParser::Parse(
    const FVector2F& defaultValue,
    const std::shared_ptr<StoredDocumentNode>& data) const
{
    const std::string methodName = "SuperSerializableParser::Parse(const FVector2F&,const std::shared_ptr<StoredDocumentNode>&)";
    FVector2F returnVector;
    {
        std::shared_ptr<StoredDocumentAttribute> valueAttribute = data->Attribute("X", CaseSensitivity::IgnoreCase);
        if (!valueAttribute)
        {
            Log::Error("X value not found in Vector2F property.", methodName);
            return defaultValue;
        }

        float value = 0;
        if (FloatingPointHelpers::TryParse(valueAttribute->Value(), value))
        {
            returnVector.SetX(value);
        }
        else
        {
            Log::Error("Could not parse X value in Vector2F. Value: " + valueAttribute->Value(), methodName);
            return defaultValue;
        }
    }

    {
        std::shared_ptr<StoredDocumentAttribute> valueAttribute = data->Attribute("Y", CaseSensitivity::IgnoreCase);
        if (!valueAttribute)
        {
            Log::Error("Y value not found in Vector2F property.", methodName);
            return defaultValue;
        }

        float value = 0;
        if (FloatingPointHelpers::TryParse(valueAttribute->Value(), value))
        {
            Log::Error("Could not parse Y value in Vector2F. Value: " + valueAttribute->Value(), methodName);
            returnVector.SetY(value);
        }
        else
        {
            return defaultValue;
        }
    }

    return returnVector;
}
```

There are some key features of this code:
1. When there are errors, this does not throw exceptions instead it returns default.
2. When there are errors, it logs errors - these will write logs in production final.
3. Everything is kept quite neat and easily debug-able. `StoredDocument` is always a text based file used in development not production, attempt to make code which used this type easy to step through whilst not being 'wild' with memory.

**Parse from Parent**

This method is a pass through method and is how the node is actually loaded. It is likely to be replaced with a templated version of the method at some point as it is boiler plate however for now you can simply copy the implementations used by others in the implementation to pass data down the chain.

```c++
FVector2F SuperSerializableParser::ParseFromParent(
    const std::string& name,
    const FVector2F& defaultValue,
    const std::shared_ptr<StoredDocumentNode>& parentOfProperties) const
{
    for (std::shared_ptr<StoredDocumentNode> child = parentOfProperties->GetFirstChild(); child; child = child->GetAdjacentNode())
    {
        if (child->Name() != "Property")
        {
            continue;
        }

        std::shared_ptr<StoredDocumentAttribute> nameAttribute = child->Attribute("Name", CaseSensitivity::IgnoreCase);
        if (!nameAttribute)
        {
            continue;
        }

        if (nameAttribute->Value() != name)
        {
            continue;
        }

        return Parse(defaultValue, child);
    }

    return defaultValue;
}
```

**Tasks**

- [ ] Add a serialize method
- [ ] Add a parse method
- [ ] Add a parse from parent method
