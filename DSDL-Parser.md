# Dsdl Parser
The dsdl parser reads a dsdl repository, and generates a structure that holds all compound types definitions present. They are stored in the variable ParsedDsdlDict. 

## ParsedDsdlDict
This is a <string, CompoundType> dictionary, where the key is the subject name (ie. 12.foo.1.0.uavcan => foo), and the compound type lists the contents, version, subject id etc. of the file. 

## Padding
Where padding is required, this is added during parsing of the dsdl files in the form of void fields. For example, a padding of 4 bits required as a compound type field is parsed is implemented by adding a void4 to the field list.