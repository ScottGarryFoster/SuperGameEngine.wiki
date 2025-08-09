# Summary
Super Enums are generated enums with more code and expandability than basic enum classes in C++.
They are defined in an XML file with the .superenum extension and generated with SuperGenerator.

# Features
1. The size of the enum is automatic
2. An extra static class is generated with methods like String conversion and Listing.
3. Include Files which will find the correct location even if the enum moves.

# How to use
1. Create a .superenum file (see below for the format)
2. Run the SuperGenerator application (from the Tools folder)
3. Regenerate any project and see the .h for the enum.

# How to author a SuperEnum
All SuperEnums begin with the same tag: `<SuperEnum>` which encapsulates all the information.

## Main Tag
If a 'Type' attribute is added to the main tag such as: `<SuperEnum Type="Standard">` it will override the default which is standard.
These are the types:
1. Standard - An enum with values in order
2. BitFlag - An enum which may have its values set as a flag. This will have more methods in the extras class.

## Header Tag
Within `<SuperEnum>` a header tag can be added. The contents within are then code printed at the top of the page.
For example:
```XML
<Header>
    #pragma once
</Header>
```

## Additional Includes
As is obvious code such as includes could be added into the header directly however if the enum file moves the link will break. The tag `<AdditionalIncludes>` can be added which is setup such to never fail.

The child of this tag is `<Include RootPath="Folder1\Folder2\File.h" \>` which needs to be the complete path from the repo path. What the code will do is figure out where the enum file is from the repo folder, prepend relative markers and then append this path. This means this path will not fail to find your path provided it is a path **relative to the root of the repo**.
Example:
```XML
<AdditionalIncludes>
   <Include RootPath="FatedQuest.Libraries\SharedEnums\Objects\EnumFilterFactory.h" />
</AdditionalIncludes>
```
```c++
#include "../../../../../../FatedQuest.Libraries\SharedEnums\Objects\EnumFilterFactory.h"
```
## Namespace
The simplest tag is namespace. It does not need any body and it used to define the main body (not the header or non-extra footer) into the namespace. 
Define it thus:
```XML
<Namespace Name="SuperGameEngine" />
```

## Enum Comment
To add a comment to your enum, add `<EnumComment>` to the `<SuperEnum>` body and the body of this tag will become the comment. Indents will not pass through into the file but line spaces will (this is the case with all comments currently).

Example:
```XML
<EnumComment>
   The method to split the UVs upon the texture.
   This ensures we can define several methods which can be later be read in,
   without defaulting to always using the in tool define method which would be
   slower when loading say a large uniform tileset.
</EnumComment>
```
```c++
/// <summary>
/// The method to split the UVs upon the texture.
/// This ensures we can define several methods which can be later be read in,
/// without defaulting to always using the in tool define method which would be
/// slower when loading say a large uniform tileset.
/// </summary>
enum class SplitUVMethod : uint8_t
```

## Enum Value
The enum value is the main body. Added within the root `<SuperEnum>` node, `<EnumName>` has these attributes:
1. Name - The actual name of the Enum. Note: Enums must begin with a letter (follow general C++ rules)

In the body of `<EnumName>` each tag is an option of the enum. **The name of each node within is the name of a value of the enum**, for instance this: `<GitHub />` within the `<EnumName Name="Microsoft">` body would create a value of 'Microsoft::Github'. In the body of the value you may add a comment which is added to the enum, note no indents are carried over to the header. Enum values can have these attributes:
1. Value - Override the value generated. The values are in order and this will affect the values after the one set.
2. HideFromLists - Allows you to hide a debug value from lists produced in the extras collections. True hides and False is default.

```XML
<EnumName Name="SplitUVMethod">
   <Unknown Value="0" HideFromLists="true">
      Only used for unsuccessful parsing.
   </Unknown>
   <Predefined>
      All tiles are predefined in the asset file.
   </Predefined>
   <UniformByPixel>
      A width and height is defined across the entire image.
      These are all the tiles.
   </UniformByPixel>
</EnumName>
```
```c++
enum class SplitUVMethod : uint8_t
{
    /// <summary>
    /// Only used for unsuccessful parsing.
    /// </summary>
    Unknown = 0,

    /// <summary>
    /// All tiles are predefined in the asset file.
    /// </summary>
    Predefined,

    /// <summary>
    /// A width and height is defined across the entire image.
    /// These are all the tiles.
    /// </summary>
    UniformByPixel,
};
```

## Namespace Footer and Footer
There are two footers which can be added within the root node `<SuperEnum>`.

`<Footer>` will print the code at the very bottom of the file outside of the namespace, at the very bottom of the file.
`<NamespaceFooter>` will print the code at the bottom of the file but within the namespace given. This will be after the Extras class.

Example:
```XML
<Footer>
   namespace FatedQuestLibraries
   {
      REGISTER_TOOLS_ENUM_FILTER("AssetTemplateLayoutMapType", EAssetTemplateLayoutMapType::ToVectorValues());
   }
</Footer>
```
```c++
namespace FatedQuestLibraries
{
    REGISTER_TOOLS_ENUM_FILTER("AssetTemplateLayoutMapType", EAssetTemplateLayoutMapType::ToVectorValues());
}
```

# Extra Methods
One of the main methods of using super enums is the extra methods, this section explains the current set of extra methods.

## Standard
These are all the extra methods provided if 'standard' is used.
1. static KeyOrButtonState Min() - The lowest value by numeric item. *
2. static KeyOrButtonState Max() - The highest value by numeric value. *
3. static std::vector<KeyOrButtonState> ToVector() - Lists items in the enum in a vector form. *
4. static std::vector<std::string> ToVectorValues() - Lists only the values in a string form of the enum. *
5. static std::string ToString(KeyOrButtonState value) - Converts the enum value to a string.
6. static KeyOrButtonState FromString(std::string value, bool checkCase = true) - Convers a string into the enum value. If check case is false then this is handled internally.

## BitFlag
These are methods is BitFlag is used. Standard methods are also included.

Example Used:
```c++
    enum class KeyOrButtonState : uint8_t
    {
        /// <summary>
        /// Only used for unsuccessful parsing.
        /// </summary>
        Unknown = 0,

        /// <summary>
        /// Key is not pressed at all.
        /// Default state.
        /// </summary>
        Unpressed = 1 << 0,

        /// <summary>
        /// Has just been pressed. Always also means down. Fires first frame.
        /// </summary>
        Pressed = 1 << 1,

        /// <summary>
        /// Key is down. Fires every frame.
        /// </summary>
        Down = 1 << 2,

        /// <summary>
        /// Key was just release. Fires first frame.
        /// </summary>
        Up = 1 << 3,
    };
```

Operator Overrides methods are added below the main class to add functionality to the class:
```c++
    inline KeyOrButtonState operator | (KeyOrButtonState lhs, KeyOrButtonState rhs)
    {
        using T = std::underlying_type_t <KeyOrButtonState>;
        return static_cast<KeyOrButtonState>(static_cast<T>(lhs) | static_cast<T>(rhs));
    }

    inline KeyOrButtonState& operator |= (KeyOrButtonState& lhs, KeyOrButtonState rhs)
    {
        lhs = lhs | rhs;
        return lhs;
    }

    inline KeyOrButtonState operator & (KeyOrButtonState lhs, KeyOrButtonState rhs)
    {
        using T = std::underlying_type_t <KeyOrButtonState>;
        return static_cast<KeyOrButtonState>(static_cast<T>(lhs) & static_cast<T>(rhs));
    }

    inline KeyOrButtonState& operator &= (KeyOrButtonState& lhs, KeyOrButtonState rhs)
    {
        lhs = lhs | rhs;
        return lhs;
    }
```

The follow are added to the extra class which is named 'E' then the name of your enum.
```c++
/// <summary>
/// Test to see whether value has the given flag.
/// </summary>
/// <param name="origin">Origin to look for flag in. </param>
/// <param name="lookFor">Value to look for. </param>
/// <returns>True means has flag. </returns>
static bool HasFlag(KeyOrButtonState origin, KeyOrButtonState lookFor)
{
   return (origin & lookFor) != KeyOrButtonState::Unknown;
}
```