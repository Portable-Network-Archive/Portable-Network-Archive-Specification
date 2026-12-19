## 2. Data Representation

This chapter discusses basic data representations used in PNA files, as well as the expected representation of the archive data.

### 2.1 Archive layout

Conceptually, PNA archive is represented by a series of multiple entries between the start and end headers.
There are multiple types of entries, including files and directories.

Three types of archives are supported:
- An archive in which one entry consists of one file or directory and corresponding entries
- An archive consisting of an entry that is a collection of multiple entries
- Archives that combine the above two types, allowing for a mix of individual entries and collections within the same archive

Optionally, PNA archive can be split.
Splitting is allowed across entries.

### 2.2. Integers and byte order

Unless a payload format specifies otherwise, all integers that require more than one byte must be in network byte order: the most significant byte comes first, then the less significant bytes in descending order of significance (MSB LSB for two-byte integers, B3 B2 B1 B0 for four-byte integers). The highest bit (value 128) of a byte is numbered bit 7; the lowest bit (value 1) is numbered bit 0. Values are unsigned unless otherwise noted. Values explicitly noted as signed are represented in two's complement notation.

### 2.3 Text encodings

Character information, including the path for each entry, must be encoded in UTF-8 unless its format specifies otherwise. The POSIX.1e and Darwin ACL formats store principal names as opaque bytes rather than UTF-8 text (see [aCLS](../chunk_specifications/index.md#4271-acls-access-control-list)).
