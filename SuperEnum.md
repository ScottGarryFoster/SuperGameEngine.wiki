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

