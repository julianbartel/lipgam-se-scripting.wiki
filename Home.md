This is the description of all provided scripts and how to integrate them.

# Usage of custom data field
Our scripts use the custom data field of terminal blocks, to control how to interact with them.
The custom data is evaluated as a key-value-collection, where each line represents a key-value-pair. Key and values are separated by the first colon (':') in line. See the following example:

    Key1: Some Value
    Key2:The next colon: does not separate the value but is simply part of it
    AnotherKey: Another value

Keys and Values are trimmed.
Keys and Values can contain any character, athough it is suggested to use only alphanumeric characters ([A-Za-z0-9]) for keys.

# Common Entries
`Section` Assings the block to a section of the station/ship. This is used, to separate the station in (more or less) independent parts.

`SubSection` Assings the block to a specific room within the section.