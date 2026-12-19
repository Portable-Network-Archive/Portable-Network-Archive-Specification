## 4. Chunk Specifications

### 4.1. Critical chunks

#### 4.1.1. AHED Archive header

The AHED chunk must appear FIRST. It contains:

| Significance             |  Size  | Description          |
|:-------------------------|:------:|:---------------------|
| Major version            | 1-byte | Major version of PNA |
| Minor version            | 1-byte | Minor version of PNA |
| General purpose bit flag | 2-byte | Bit flags            |
| Archive number           | 4-byte | Archive number       |

##### Major version

Currently, only 0 is defined.
It may be changed if there is a change in the structure of each chunk that makes up PNA.

##### Minor version

Currently, only 0 is defined.
It may be changed when there is a change in the type of chunks that make up PNA.

##### General purpose bit flag

__Bit 0__ ~ __Bit 15__: currently not used. Reserved for future use. Encoders MUST set these bits to `0`. Decoders MUST ignore the values of these bits when reading; future specification revisions may assign meanings.

##### Archive number

Contains the number of the archive when the archive is split.  
Archive number is start with 0.

### 4.1.2. AEND Archive tailer

This chunk must appear last.
This signals the end of PNA data stream.
The chunk data area is empty.
Decoders should not load more than this chunk.

### 4.1.3. ANXT Archive continues marker

Indicates that the archive is split and the following file exists.
The Archive number field of the `AHED` chunk of the next file will be the value of the Archive number field of the `AHED` chunk of the current file incremented by 1.
The chunk data area is empty.

### 4.1.4. FHED File header

Basic information about each entry is stored.

| Significance       |  Size  | Description        |
|:-------------------|:------:|:-------------------|
| Major version      | 1-byte | Major version      |
| Minor version      | 1-byte | Minor version      |
| Entry kind         | 1-byte | Entry kind         |
| Compression method | 1-byte | Compression method |
| Encryption method  | 1-byte | Encryption method  |
| Cipher mode        | 1-byte | Cipher mode        |
| Path               | n-byte | File path          |

##### Entry kind

The entry kind is recorded.
0 is regular file
1 is directory
2 is symbolic link
3 is hard link
4 is a file that has previously appeared in the archive

##### Compression method

The compression method is recorded.
0 is not compression
1 is deflate
2 is zstandard
4 is lzma

##### Encryption method

The encryption method is recorded.
0 is not encryption
1 is AES (Rijndael)
2 is Camellia

When this field value is 0, `PHSF` chunk is not required.

##### Cipher mode

Cipher mode of encryption.

| Value | Mode | Authentication |
|---|---|---|
| `0` | CBC | No |
| `1` | CTR | No |
| `2` | GCM (AEAD) | Yes |

The encrypted datastream layout for `Cipher mode = 2` (GCM) is defined in [§7.5 AEAD Datastream Layout](../cipher_modes/index.md#75-aead-datastream-layout).

Not interested in the value of this field, if Encryption method field value is 0.

##### File path

The path of entry is encoded by UTF-8.
The / is used as a path separator.
Paths should not contain / at the leading or trailing.
Decoders should ignore them even if they contain a leading or trailing /.

#### FHED field values (PNA method code)

The `Compression method`, `Encryption method`, and `Cipher mode` fields in the FHED chunk must be set to the following PNA method codes (integer values):

| Field               | Value | Algorithm/Mode        | Note                       | Defined in                                                         |
|:--------------------|------:|:----------------------|:---------------------------|:-------------------------------------------------------------------|
| Compression method  | 0     | No compression        |                            |                                                                    |
|                     | 1     | Deflate               | zlib compatible            | [§5.1](../compression_algorithms/index.md#51-deflate)              |
|                     | 2     | Zstandard             |                            | [§5.2](../compression_algorithms/index.md#52-zstandard)            |
|                     | 4     | LZMA                  | xz                         | [§5.3](../compression_algorithms/index.md#53-lzma)                 |
| Encryption method   | 0     | No encryption         |                            |                                                                    |
|                     | 1     | AES (Rijndael)        | 256-bit key                | [§6.1](../cipher_algorithms/index.md#61-rijndael)                  |
|                     | 2     | Camellia              | 256-bit key                | [§6.2](../cipher_algorithms/index.md#62-camellia)                  |
| Cipher mode         | 0     | CBC                   | Cipher Block Chaining      | [§7.1](../cipher_modes/index.md#71-cipher-block-chaining-mode-cbc) |
|                     | 1     | CTR                   | Counter Mode               | [§7.2](../cipher_modes/index.md#72-counter-mode-ctr)               |
|                     | 2     | GCM                   | Galois/Counter Mode (AEAD) | [§7.4](../cipher_modes/index.md#74-galoiscounter-mode-gcm)         |

**Note:**
- Do not use algorithm-internal method codes (such as zlib's method/flags code) in these fields. Only the PNA method code (integer value) must be stored in the FHED chunk fields.
- For extensions or private algorithms, use values 64 or greater as recommended in the encoder guidelines.

#### 4.1.5. PHSF Password hash

The PHSF chunk provides the password-based key derivation function (KDF) algorithm identifier, parameters, and salt used in key derivation for encrypted entries.
The chunk name is historical; PHSF does not contain a password hash output or an encryption key.
This chunk must appeared after `FHED` chunk and before `FDAT` chunk.  
If the value of the Encryption method field of `FHED` chunk is not 0, this chunk is required.

|  size   | description |
|:-------:|:------------|
| n-byte  | PHC-compatible KDF parameter string |

About [PHC string format](https://github.com/P-H-C/phc-string-format/blob/master/phc-sf-spec.md)

The PHSF data field stores only public KDF metadata: the KDF algorithm name, its cost parameters, and the salt. Encoders MUST NOT store the derived key, password hash output, Argon2 tag, PBKDF2 output, or any other KDF output in the PHSF chunk. When using a PHC-compatible string representation, the final hash/output component of the PHC string MUST be omitted.

For AEAD encrypted datastreams, the PHSF data field identifies the KDF parameters used to derive the 32-byte master key `K_master` ([§8.3](../key_derivation_algorithms/index.md#83-hkdf-aead-stream-key-derivation)).

### 4.1.6. FDAT File data

The actual data of the file is recorded.
Multiple of these chunks are permitted for a single entry.

### 4.1.7. FEND File tailer

This signals the end of the entry data stream.
The chunk data area is empty.

### 4.1.8. SHED Solid mode header

Basic information of Solid mode archive is stored.

| significance       |  size   | description        |
|:-------------------|:-------:|:-------------------|
| Major version      | 1-byte  | Major version      |
| Minor version      | 1-byte  | Minor version      |
| Compression method | 1-byte  | Compression method |
| Encryption method  | 1-byte  | Encryption method  |
| Cipher mode        | 1-byte  | Cipher mode        |

The encrypted datastream layout for `Cipher mode = 2` (GCM) is defined in [§7.5 AEAD Datastream Layout](../cipher_modes/index.md#75-aead-datastream-layout).

### 4.1.9. SDAT Solid mode data

Solid mode archive data.
Contains chunks representing entries.

#### 4.1.9.1 Structure of Entries in SDAT

In solid mode archives, the `SDAT` chunk contains a continuous stream of data representing multiple entries.
Unlike per-entry mode where each entry is composed of discrete `FHED` through `FEND` chunks within the archive, the `SDAT` chunk serializes these chunks together within its own data stream.

The following structural rules apply to the contents of an `SDAT` chunk:

- The `SDAT` chunk MUST contain a sequence of standard entry structures, each beginning with a `FHED` chunk and ending with a corresponding `FEND` chunk.
- All chunks appearing within an `SDAT` chunk must conform to the same structure, layout, and constraints as defined for individual entries in per-entry mode.
- Ancillary chunks (e.g., `cTIM`, `fPRM`, `xATR`) may appear between `FHED` and `FEND`, following the same rules as in regular entry mode.
- Encryption and compression, if applied to the solid stream, are performed **after** the entire SDAT datastream has been composed.

Each entry in solid mode is not stored as an independent top-level chunk sequence in the file but is instead **embedded** within the data field of the `SDAT` chunk.
Decoders must parse the contents of `SDAT` as a logical concatenation of standard entry structures.

The use of solid mode is intended to improve compression efficiency by processing similar files together as a single compression/encryption unit.

**Example structure of SDAT content (conceptual):**

```
[ FHED | Ancillary* | FDAT* | FEND ]
[ FHED | Ancillary* | FDAT* | FEND ]
...
```

The outer `SDAT` chunk may be followed by additional `SDAT` chunks if the solid data stream is split. These must be interpreted as a single contiguous logical stream, terminated by the `SEND` chunk.

### 4.1.10. SEND Solid mode tailer

This signals the end of the solid data stream.  
The chunk data area is empty.

### 4.2. Ancillary chunks

All Auxiliary Chunks must appear before the `AEND` chunk.

#### 4.2.1 Timestamp information

##### 4.2.1.1 cTIM Created timestamp

The creation datetime is recorded in Unix time.
When this chunk appears after the `FHED` chunk and before the `FEND` chunk, it indicates the creation datetime of the entry.

|  size  | description    |
|:------:|:---------------|
| 8byte  | Unix timestamp |

##### 4.2.1.2 mTIM Modified timestamp

The last modified datetime is recorded in Unix time.
When this chunk appears after the `FHED` chunk and before the `FEND` chunk, it indicates the last modified datetime of the entry.

|  size  | description    |
|:------:|:---------------|
| 8byte  | Unix timestamp |

##### 4.2.1.3 aTIM Accessed timestamp

The last accessed datetime is recorded in Unix time.
When this chunk appears after the `FHED` chunk and before the `FEND` chunk, it indicates the last accessed datetime of the entry.

|  size  | description    |
|:------:|:---------------|
| 8byte  | Unix timestamp |

##### 4.2.1.4 cTNS Created timestamp (Nanoseconds)

Provides the nanosecond portion of the file creation time, to be used in conjunction with the `cTIM` chunk.

- **Context**: Must appear after the `FHED` chunk and before the `FEND` chunk.
- **Dependency**: Ignored unless `cTIM` is also present.
- **Interpretation**: `cTIM` seconds + (`cTNS` / 1_000_000_000.0)

| Size   | Description                              |
|--------|------------------------------------------|
| 4-byte | Unsigned integer (`u32`), nanoseconds    |

Valid values are in the range `0 <= value < 1,000,000,000`.

##### 4.2.1.5 mTNS Modified timestamp (Nanoseconds)

Provides the nanosecond portion of the last modified time, to be used in conjunction with the `mTIM` chunk.

- **Context**: Must appear after the `FHED` chunk and before the `FEND` chunk.
- **Dependency**: Ignored unless `mTIM` is also present.
- **Interpretation**: `mTIM` seconds + (`mTNS` / 1_000_000_000.0)

| Size   | Description                              |
|--------|------------------------------------------|
| 4-byte | Unsigned integer (`u32`), nanoseconds    |

Valid values are in the range `0 <= value < 1,000,000,000`.

##### 4.2.1.6 aTNS Accessed timestamp (Nanoseconds)

Provides the nanosecond portion of the last accessed time, to be used in conjunction with the `aTIM` chunk.

- **Context**: Must appear after the `FHED` chunk and before the `FEND` chunk.
- **Dependency**: Ignored unless `aTIM` is also present.
- **Interpretation**: `aTIM` seconds + (`aTNS` / 1_000_000_000.0)

| Size   | Description                              |
|--------|------------------------------------------|
| 4-byte | Unsigned integer (`u32`), nanoseconds    |

Valid values are in the range `0 <= value < 1,000,000,000`.

**Decoder Notes**:
- If any `*TNS` chunk is present without its corresponding `*TIM` chunk, it must be ignored.
- Values outside the range `[0, 999_999_999]` are invalid and must cause a decoder error.
- Encoders should omit `*TNS` chunks unless sub-second precision is explicitly needed.

#### 4.2.2 permission information

##### 4.2.2.1 fPRM File permission

File permissions are recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description           |
|:-------------|:------:|:----------------------|
| uid          | 8-byte | user ID               |
| uname length | 1-byte | length of uname       |
| uname        | n-byte | Unix user name        |
| gid          | 8-byte | group ID              |
| gname length | 1-byte | length of gname       |
| gname        | n-byte | Unix group name       |
| permissions  | 2-byte | file permission bytes |

`fPRM` is deprecated; the owner information chunks (§4.2.6) supersede it.

#### 4.2.3 Extended attribute

##### 4.2.3.1 xATR Extended attribute

An extended attribute are recorded.
this chunk appeared after `FHED` chunk and before `FEND` chunk. this chunk can appear many times.

| significance |  size  | description           |
|:-------------|:------:|:----------------------|
| name length  | 4-byte | length of name        |
| name         | n-byte | attribute name        |
| body length  | 4-byte | length of body        |
| body         | n-byte | attribute value       |
| flags        | 1-byte | attribute flags (optional) |

The flags field MAY be omitted. An absent flags field is equivalent to `0x00`.

| Bit mask | Meaning |
|:---------|:--------|
| `0x80` | The attribute is required for correct interpretation of the file (Windows `FILE_NEED_EA`). |

#### 4.2.4 Link target type

##### 4.2.4.1 fLTP Link target type

The link target type for link entries is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.
This chunk is meaningful only when the `Entry kind` field of the `FHED` chunk is `2` (symbolic link) or `3` (hard link).

| significance     |  size  | description           |
|:-----------------|:------:|:----------------------|
| link target type | 1-byte | link target type code |

##### Link target type code

The link target type is recorded.
0 is unknown (reserved for explicit unknown)
1 is file
2 is directory

Values 3 through 63 are reserved for future public extensions.
Values 64 through 255 are reserved for private extensions.

##### Constraints

- Encoders MAY write `fLTP` on entries whose `FHED.Entry kind` is not `2` (symbolic link) or `3` (hard link); decoders MUST ignore `fLTP` in such cases.

##### Directory hard link

When `FHED.Entry kind` is `3` (hard link) and the link target type is `2` (directory), the entry represents a **directory hard link** (see Glossary): a hard link whose target is a directory. This is the canonical PNA encoding for directory-target link semantics, and corresponds to platform-native constructs such as Windows NTFS junctions.

On systems that cannot create hard links to directories (e.g., POSIX-compliant file systems that prohibit hardlink-to-directory), implementations MAY fall back to creating a symbolic link to the target directory when extracting such entries. This fallback is a local substitution at extraction time and does not modify the on-wire `FHED.Entry kind` or `fLTP` values.

#### 4.2.5 Raw file size hint

##### 4.2.5.1 fSIZ Raw file size hint

A hint of the byte count of the source file, prior to any compression or encryption, is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size   | description                 |
|:-------------|:-------:|:----------------------------|
| size         | n-byte  | Big-endian unsigned integer |

The chunk data consists of zero or more bytes representing the size as a big-endian unsigned integer. Decoders MUST interpret a zero-length chunk data as a size of zero.

##### Constraints

- Encoders MAY write `fSIZ` for any entry kind; for entries whose `FHED.Entry kind` is not `0` (regular file), the value has no defined semantics and decoders MUST ignore it.
- `fSIZ` is informational. The value is a hint only. Decoders MUST NOT rely on it for buffer allocation, memory reservation, or security decisions, and MUST NOT require the reported size to match the actual size of the decompressed and decrypted entry data.

#### 4.2.6 owner information

##### 4.2.6.1 fUId Owner user ID

The owner user ID is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description |
|:-------------|:------:|:------------|
| uid          | 8-byte | user ID     |

##### 4.2.6.2 fGId Owner group ID

The owner group ID is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description |
|:-------------|:------:|:------------|
| gid          | 8-byte | group ID    |

##### 4.2.6.3 fONm Owner user name

The owner user name is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description     |
|:-------------|:------:|:----------------|
| uname length | 1-byte | length of uname |
| uname        | n-byte | user name       |

##### 4.2.6.4 fGNm Owner group name

The owner group name is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description     |
|:-------------|:------:|:----------------|
| gname length | 1-byte | length of gname |
| gname        | n-byte | group name      |

##### 4.2.6.5 fOSi Owner SID

The owner security identifier is recorded as its string representation.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description   |
|:-------------|:------:|:--------------|
| sid length   | 1-byte | length of sid |
| sid          | n-byte | SID string    |

##### 4.2.6.6 fGSi Owner group SID

The owner group security identifier is recorded as its string representation.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description   |
|:-------------|:------:|:--------------|
| sid length   | 1-byte | length of sid |
| sid          | n-byte | SID string    |

##### 4.2.6.7 fMOd POSIX permission mode

The POSIX permission mode is recorded.
This chunk appeared after `FHED` chunk and before `FEND` chunk.

| significance |  size  | description          |
|:-------------|:------:|:---------------------|
| mode         | 2-byte | permission mode bits |

##### Constraints

- `fMOd` carries permission bits only (the nine rwx bits and the setuid, setgid, and sticky bits). It does not carry file-type bits; `FHED.Entry kind` is the sole authority for the entry type.
- Bits other than those above are reserved and MUST be 0. Decoders MUST ignore reserved bits.

#### 4.2.7 Access control information

##### 4.2.7.1 aCLS Access control list

The `aCLS` chunk records an entry's access control list (ACL). It is a public ancillary chunk and is unsafe to copy (see [Chunk naming conventions](../file_structure/index.md#36-chunk-naming-conventions)).

| significance | size   | description                             |
|:-------------|:------:|:----------------------------------------|
| Format ID    | 2-byte | Unsigned ACL format identifier          |
| Payload      | n-byte | Representation defined by the Format ID |

The Format ID is in network byte order. It determines the layout and byte order of the remaining chunk data.

###### 4.2.7.1.1 Constraints

- `aCLS` is optional and MUST NOT appear more than once in an entry.
- `aCLS` MAY appear anywhere between `FHED` and `FEND`, subject to the [Chunk Ordering Rules](../chunk_ordering_rules/index.md). It has no ordering dependency on other ancillary chunks.
- In solid mode, `aCLS` belongs to an entry within the `SDAT` datastream, not the enclosing solid entry.
- `aCLS` MAY occur with any `FHED.Entry kind`. For a symbolic link the ACL describes the link itself, not its target. For hard links that share an underlying object, it describes that object. For directory hard links ([§4.2.4.1](#4241-fltp-link-target-type)), including NTFS junctions, the ACL describes the object represented by the entry without requiring traversal of the target. Conflicting ACLs on entries referring to the same object do not invalidate the archive.
- Absence of `aCLS` means that no ACL is recorded by this chunk. It does not indicate that the source ACL was empty or absent.
- The interpretation of absent and empty ACLs within a payload is defined by the ACL format. The payload describes the recorded ACL information; it does not specify acquisition completeness or an operation to perform on the destination.

###### 4.2.7.1.2 Format identifiers

A Format ID identifies both an ACL model and an encoding of that model. An incompatible revision of a public format MUST use a new Format ID. A public Format ID MUST NOT be redefined.

| Value             | Format                             |
|:------------------|:-----------------------------------|
| `0x0000`          | Reserved (invalid Format ID)       |
| `0x0001`          | POSIX.1e ACL v1                    |
| `0x0002`          | PNA Extended NFSv4 ACL v1          |
| `0x0003`          | Windows NT ACL v1                  |
| `0x0004`          | Darwin ACL v1                      |
| `0x0005`          | PNA Extended NFSv4.1 ACL v1        |
| `0x0006`–`0x7FFF` | Reserved for future public formats |
| `0x8000`–`0xFFFF` | Private formats                    |

Private format meanings are defined by agreement among participating implementations. Private values are not globally unique; the specification does not establish a collision-avoidance mechanism. An implementation MUST NOT infer a private format's meaning merely from an unfamiliar identifier.

###### 4.2.7.1.3 Unknown and malformed data

An `aCLS` chunk with fewer than two data bytes, Format ID 0, a duplicate `aCLS` in one entry, or a malformed payload of a supported format constitutes an ACL metadata error. See [§12.1](../recommendations_for_decoders/index.md#121-error-checking) for handling errors in ancillary chunks.

An unrecognized nonzero Format ID is not an error. Decoders MAY ignore the payload. PNA editors MUST treat an unsupported format as an unrecognized unsafe-to-copy ancillary chunk according to [Chunk Ordering Rules](../chunk_ordering_rules/index.md).

Unknown values in fields whose layout is defined by the format do not constitute errors solely because their semantics are unknown. Such values MUST be retained without interpretation when preserving the recorded ACL. If a discriminator has no defined field layout, decoders MUST NOT interpret the payload using a known layout. The payload may be handled as opaque data. The constraints of each ACL format still apply.

All fields and referenced data MUST lie within the payload. Decoders MUST check that lengths, offsets and counts, when interpreted according to the ACL format, do not require data beyond the payload.

###### 4.2.7.1.4 Relationship to other metadata

The ACL does not record the entry's owner or owning group. Owner information is recorded as specified in [§4.2.6](#426-owner-information). Special principals denoting the owner or owning group refer to the object represented by the entry. No owner information chunk is required by `aCLS`. Named principals in an ACL are independent of the owner information chunks.

The ACL and `fMOd` describe permission information according to their respective models. The special mode bits (set-user-ID, set-group-ID and sticky) in `fMOd` remain independent information. An audit-only component does not replace ordinary access permissions. Model-specific relationships are given below; this specification does not prescribe a restoration precedence.

An inconsistency between independent ancillary chunks is not a format error. An editor may modify another ancillary chunk without modifying `aCLS`, subject to the general chunk ordering rules.

ACL information may also be recorded in other metadata, such as `xATR` or private chunks. Such metadata MAY coexist with `aCLS`. No agreement or precedence among these representations is required.

###### 4.2.7.1.5 POSIX.1e ACL v1

The payload represents the POSIX.1e access ACL and default ACL independently. All integers are unsigned and encoded in network byte order. Fields are packed without alignment padding.

| significance        | size     | description                       |
|:--------------------|:--------:|:----------------------------------|
| Access entry count  | 4-byte   | Number of ACEs in the access ACL  |
| Access entries      | variable | That number of POSIX ACEs         |
| Default entry count | 4-byte   | Number of ACEs in the default ACL |
| Default entries     | variable | That number of POSIX ACEs         |

Each count is zero or at least three. Zero means that no ACL entries of the corresponding component are recorded; nonzero counts describe a POSIX.1e ACL satisfying the constraints below. A zero count does not assert acquisition completeness or prescribe clearing a destination ACL. Both counts may be zero. Default ACLs have directory-specific semantics. The payload contains no trailing fields or bytes.

**POSIX ACE**

| significance | size                 | description                   |
|:-------------|:--------------------:|:------------------------------|
| Tag          | 1-byte               | Entry type                    |
| Permissions  | 1-byte               | POSIX read/write/execute bits |
| Qualifier    | 8-byte (conditional) | UID or GID                    |
| Name length  | 2-byte (conditional) | Length of Name in bytes       |
| Name         | n-byte (conditional) | Principal name bytes          |

The Qualifier, Name length, and Name fields are present only for `USER` and `GROUP` tags. No placeholder qualifier or name fields occur for other tags.

| Tag value | Meaning     | Additional fields      |
|:---------:|:------------|:-----------------------|
| 0         | `USER_OBJ`  | None                   |
| 1         | `USER`      | UID, name length, name |
| 2         | `GROUP_OBJ` | None                   |
| 3         | `GROUP`     | GID, name length, name |
| 4         | `MASK`      | None                   |
| 5         | `OTHER`     | None                   |

The Permissions byte uses bit 2 for read, bit 1 for write, and bit 0 for execute/search. Bits 3–7 are reserved and MUST be zero in this format. Tags other than 0–5 and nonzero reserved bits do not have defined POSIX.1e v1 representations.

The qualifier is a numeric UID for `USER` or numeric GID for `GROUP`. The name, when present, is an alternative representation of the same principal. Its length counts bytes, not characters; a length of zero denotes no name. The name is an opaque byte sequence in the principal-name representation of the source environment (see §2.3). Its length is limited to 65535 bytes. No additional character encoding or normalization requirement is imposed. No name-to-ID lookup, priority, or identity mapping method is specified. The numeric qualifier is mandatory for these tags; zero is an ordinary numeric value, not a missing-value sentinel.

`USER_OBJ` and `GROUP_OBJ` refer to the object's owner and owning group, respectively, without embedding their identifiers.

**Constraints**

Each nonempty access ACL and each nonempty default ACL is interpreted independently under POSIX.1e ACL semantics. Each contains exactly one `USER_OBJ`, `GROUP_OBJ`, and `OTHER` ACE; at most one `MASK`; and no duplicate numeric qualifiers within the same named tag. A `MASK` is required if a `USER` or `GROUP` ACE is present. A mask without named ACEs is permitted. Numeric UID and GID are distinct identifier classes. ACE order is not significant; decoders MUST NOT require a canonical order.

A default ACL describes inheritance for newly created objects, not ordinary access to the containing directory. A nonempty default ACL on an object for which the model does not define default ACLs is a contextual applicability issue, not a restriction on entry kind in the binary format.

**Relationship to `fMOd`**

In a nonempty access ACL, the nine ordinary POSIX permission bits correspond to the ACL entries as follows. Owner bits correspond to `USER_OBJ`; group-class bits correspond to `MASK` when present, otherwise `GROUP_OBJ`; other bits correspond to `OTHER`. The special mode bits are not encoded in the ACL. Disagreement with the `fMOd` ordinary bits does not invalidate the wire representation of either chunk.

###### 4.2.7.1.6 PNA Extended NFSv4 ACL v1

This format is based on the ACL model described in [RFC 8881, section 6](https://datatracker.ietf.org/doc/html/rfc8881#section-6) and its NFSv4 predecessor [RFC 7530](https://datatracker.ietf.org/doc/html/rfc7530). It uses [RFC 4506](https://www.rfc-editor.org/rfc/rfc4506.html) XDR, with the PNA-specific principal representation and inherited-ACE extension defined below. It is not byte-compatible with the standard NFS ACL attribute.

The payload consists of a variable-length array of PNA NFS ACEs. The unsigned 32-bit count precedes the array. XDR alignment is relative to the beginning of the payload immediately after the two-byte Format ID, with no padding between the ID and the payload. XDR lengths are measured in bytes for variable-length opaque UTF-8 fields; XDR padding bytes are zero. All XDR integers use network byte order. The payload is fully consumed by the defined representation.

**ACE and principal representation**

The following XDR-style declarations define the PNA-specific wire structure. Type, flag and access-mask values refer to the corresponding NFSv4 ACE fields in RFC 8881 §6.2.1. The UTF-8 field below is an XDR variable-length opaque byte sequence containing valid UTF-8, following the NFS principal-name character encoding. The PNA extension also permits local names without protocol domain qualification; it does not impose NFS RPC name preparation or lookup as an archive validity condition.

```c
typedef opaque pna_utf8<>;

struct pna_nfsprincipal4 {
    unsigned hyper *numeric_id;
    pna_utf8 name;
};

union pna_nfswho4 switch (unsigned int kind) {
case 0:
    pna_utf8 special;
case 1:
    pna_nfsprincipal4 principal;
};

struct pna_nfsace4 {
    unsigned int type;
    unsigned int flag;
    unsigned int access_mask;
    pna_nfswho4 who;
};

typedef pna_nfsace4 pna_nfsacl4<>;
```

`numeric_id` uses XDR optional-data encoding (a 32-bit boolean discriminator, followed by a 64-bit unsigned integer only if present). The name field is always encoded; a zero-length name means no name. A principal MUST have at least one of numeric ID and nonempty name. A zero numeric ID is not a missing-value sentinel. No domain qualification or resolution order is required; when both facets are present they describe one principal. `ACE4_IDENTIFIER_GROUP` distinguishes named users from named groups. The two union arms distinguish reserved special principals from ordinary principal names.

The special arm represents special identifiers from RFC 8881 §6.2.1.5, including `OWNER@`, `GROUP@`, `EVERYONE@`, `INTERACTIVE@`, `NETWORK@`, `DIALUP@`, `BATCH@`, `ANONYMOUS@`, `AUTHENTICATED@`, and `SERVICE@`. `ACE4_IDENTIFIER_GROUP` has no meaning for special principals. Owner/group special principals do not duplicate the entry's owner facets. `EVERYONE@` is not the POSIX `OTHER` principal.

**ACE semantics**

| Type  | Value |
|:------|:------|
| ALLOW | 0     |
| DENY  | 1     |
| AUDIT | 2     |
| ALARM | 3     |

The access mask and flag assignments are those of RFC 8881 §6.2.1.3 and §6.2.1.4. Unlike the RFC's legacy `acl` attribute, PNA permits `ACE4_INHERITED_ACE` (`0x00000080`) in this format, retaining its meaning as an inherited ACE. This flag records inheritance exposed by local NFSv4-style ACLs; it does not change the NFS protocol.

ACE order is significant and is part of the represented ACL. Repeated principals and ACEs are allowed. An array of zero ACEs denotes an explicitly recorded empty ACL, not an absent ACL.

Unknown mask and flag bits remain representable at the binary level; this format assigns no meaning to them. They MUST NOT be silently interpreted as defined permissions. Unknown ACE types and unrecognized special identifiers with a defined wire layout remain representable and uninterpreted. XDR padding bytes MUST be zero; the optional-data discriminator MUST be 0 or 1. An unassigned principal union discriminator has no defined arm layout and cannot be interpreted as a known ACE. Whether a particular operating system or server accepts any ACL is not a binary validity condition.

###### 4.2.7.1.7 PNA Extended NFSv4.1 ACL v1

This format represents the NFSv4.1 DACL and SACL with independent ACL-wide flags, using the ACE representation and XDR encoding rules defined in §4.2.7.1.6. It is based on RFC 8881 §6.2.2, §6.2.3 and §6.4.3.2; it is not byte-compatible with the standard NFS attribute encodings.

| significance   | size     | description                        |
|:---------------|:--------:|:-----------------------------------|
| DACL flags     | 4-byte   | DACL-wide flags                    |
| DACL ACE count | 4-byte   | DACL ACE count or absence sentinel |
| DACL ACEs      | variable | DACL ACEs, if any                  |
| SACL flags     | 4-byte   | SACL-wide flags                    |
| SACL ACE count | 4-byte   | SACL ACE count or absence sentinel |
| SACL ACEs      | variable | SACL ACEs, if any                  |

The DACL always precedes the SACL. Both pairs of flags and count fields are always present, in network byte order. ACEs have the `pna_nfsace4` encoding defined in §4.2.7.1.6, with XDR alignment relative to the beginning of the payload.

For either component:

| ACE count    | Meaning                                                         |
|:-------------|:----------------------------------------------------------------|
| `0xFFFFFFFF` | No ACL for this component is represented; no ACE records follow |
| `0`          | Empty ACL                                                       |
| Other values | Number of ACE records that follow                               |

The value `0xFFFFFFFF` indicates that no ACL is recorded for this component; it is not an XDR array length. The flags field is retained at its full width even for the absence sentinel; no additional meaning or restriction is assigned to flags in that state. Either or both components may use the sentinel. No assertion about acquisition completeness is encoded.

The ACL-wide flag values are those of RFC 8881 §6.4.3.2:

| Flag                | Value        |
|:--------------------|:-------------|
| `ACL4_AUTO_INHERIT` | `0x00000001` |
| `ACL4_PROTECTED`    | `0x00000002` |
| `ACL4_DEFAULTED`    | `0x00000004` |

Known ACE types in DACL are ALLOW and DENY; known ACE types in SACL are AUDIT and ALARM. An ACE with a known type belonging to the other component is not valid in this representation. Unknown types with the defined ACE layout are retained without assigning them known semantics or moving them between components. ACE order and flags are independent for each component. Unknown flag bits are representable; their meanings are not assigned by this version. The entire payload is consumed by the defined fields.

**Relationship to `fMOd` (both NFSv4 formats)**

Ordinary access permissions are described by the combined NFSv4 ACL or by the NFSv4.1 DACL when present. A SACL alone describes auditing/alarm rules and does not supersede ordinary permissions. The special POSIX mode bits remain separate `fMOd` information. No POSIX.1e-specific one-to-one relationship between ACEs and ordinary mode bits is imposed on either NFSv4 format. Inconsistency is not a structural violation of the ACL payload. See [RFC 8881, sections 6.3 and 6.4](https://datatracker.ietf.org/doc/html/rfc8881#section-6.3) for the relationship between the ACL and mode bits.

###### 4.2.7.1.8 Windows NT ACL v1

This format uses a Microsoft self-relative security descriptor to record DACL and SACL information without embedding the object's owner and primary group identities. It is not intended to preserve the entire original security descriptor byte for byte.

**Security descriptor**

| significance        | size   | description                                                                 |
|:--------------------|:------:|:----------------------------------------------------------------------------|
| security_descriptor | n-byte | Native self-relative security descriptor, in its original external encoding |

The descriptor starts immediately after the Format ID. It uses the revision 1 [MS-DTYP security descriptor](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-dtyp/7d4dac05-9cef-4563-a058-f108abecce1d) layout with the self-relative control bit set. Offsets are relative to the beginning of the descriptor, not the Format ID. The native representation is little-endian except for fields with separately defined encodings, such as SID identifier authorities.

The Owner and Group offsets MUST be zero; the corresponding identities are not embedded in the payload. Owner facets in PNA are independent. The DACL and SACL PRESENT bits and offsets describe the recorded descriptor. All other CONTROL bits, including `SE_OWNER_DEFAULTED` and `SE_GROUP_DEFAULTED`, and the second header byte (including resource-manager control information when applicable) MUST be retained. No control bit is cleared solely because the owner or group offset is zero. This ACL projection is not required to satisfy the owner/group presence requirements of a complete descriptor for a particular Windows operation.

The fixed header is 20 bytes. A nonzero ACL offset MUST be aligned to four bytes, be outside the header, and identify an ACL contained within the descriptor. ACL headers, declared sizes, ACE counts and ACE sizes MUST be consistent with the contained data. ACE sizes MUST include their headers, respect the native four-byte alignment and remain inside the declared ACL bounds. Native ACL padding is not interpreted as additional ACEs. No fixed ordering of the offset targets is imposed.

**ACL states**

For each DACL or SACL, the native PRESENT bit and offset define the represented state:

| PRESENT bit | ACL offset | Meaning                                      |
|:------------|:-----------|:---------------------------------------------|
| 0           | 0          | Absent ACL in the recorded descriptor        |
| 1           | 0          | NULL ACL                                     |
| 1           | nonzero    | Present ACL (empty if its ACE count is zero) |

A nonzero offset with PRESENT clear is inconsistent with this representation. Absent, NULL and empty are distinct native states; in particular, a NULL DACL and an empty DACL have different access-check semantics. Absent does not assert source acquisition completeness. Both components may be absent. The other CONTROL bits retain their native meanings where applicable; the format does not require a particular filesystem to reproduce every control bit or construction state.

There is no independent component bitmap, category bitmap or acquisition-completeness marker. An encoder may record a DACL, a SACL, both, or the representable subset of native ACL information that it has chosen to record. A SACL containing only some categories of ACEs does not assert that unrepresented categories were absent from the source. No category-clearing operation is implied by the absence of an ACE. Selection of restoration operations is outside this wire format.

**ACE semantics**

DACL ACEs record discretionary access rules. SACL ACEs include auditing, integrity labels and other system security information; a SACL is not an audit log. The native ACL and ACE formats, SID representations, ACE order, object GUIDs, application/callback data, and inheritance information MUST be retained. Unknown ACE data can be retained opaquely within structurally valid native boundaries without implying that the ACE can be interpreted or applied.

The descriptor may be reconstructed with owner and group identities obtained from other PNA chunks. Those chunks are not required for structural validity of the ACL payload. The reconstruction and application of a descriptor are implementation concerns.

###### 4.2.7.1.9 Darwin ACL v1

This format extends the Darwin `kauth_acl` and `kauth_ace` representation with additional principal identity facets. It is not the complete native `kauth_filesec` blob. In particular, it does not include the native magic number or the file's owner and group UUIDs. Owner information is independent of the ACL.

**ACL representation**

All multibyte integers use network byte order. Fields are serialized consecutively without implicit alignment or padding.

| significance | size     | description                                                 |
|:-------------|:--------:|:------------------------------------------------------------|
| ace_count    | 4-byte   | Number of ACEs, or `0xFFFFFFFF` (no ACL)                    |
| acl_flags    | 4-byte   | ACL-wide flags                                              |
| aces         | variable | Ordered ACE records; omitted when ace_count is `0xFFFFFFFF` |

The representation distinguishes three cases:

- Absence of the `aCLS` chunk: ACL information was not recorded.
- `ace_count = 0xFFFFFFFF`: absence of an ACL is explicitly recorded.
- Any other count: an ACL is recorded, including an empty ACL when the count is zero.

The sentinel is based on the Darwin `KAUTH_FILESEC_NOACL` constant. The fixed header is retained even when the sentinel is used; all ACL flags values are permitted and have no assigned ACL semantics in that state. The sentinel is never interpreted as an array length. For other counts, the payload contains exactly that number of ACE records. No trailing data is permitted.

**ACE representation**

| significance   | size                 | description                                       |
|:---------------|:--------------------:|:--------------------------------------------------|
| uuid           | 16-byte              | Principal UUID in native external byte order      |
| flags          | 4-byte               | ACE kind and flags                                |
| access_mask    | 4-byte               | Darwin vnode access rights                        |
| principal_kind | 1-byte               | Principal kind                                    |
| id_present     | 1-byte               | Numeric ID presence indicator                     |
| numeric_id     | 8-byte (conditional) | Numeric UID or GID, present only when indicated   |
| name_length    | 2-byte               | Length in bytes of the optional name              |
| name           | n-byte               | Principal name bytes; zero length denotes no name |

The leading UUID, flags, and access mask correspond to the native external ACE representation. The remaining fields are PNA extensions. ACE order is meaningful and is retained.

Principal kinds:

| Value | Meaning |
|:------|:--------|
| 0     | Unknown |
| 1     | User    |
| 2     | Group   |

The encoding for `id_present` is 0 (absent) or 1 (present). Other values have no defined layout. The UUID is required; numeric ID and name are independently optional for every principal kind, including Unknown. A numeric ID for a known user or group is a UID or GID, respectively. No UID/GID class is implied by an Unknown principal kind. Unassigned principal kind values retain the same field layout and may be preserved uninterpreted.

The identity facets describe the same principal. Identity resolution, lookup order, and the choice of facets used when restoring the ACL are not specified. The name is an opaque byte sequence in the principal-name representation of the source environment (see §2.3). Its length is limited to 65535 bytes. No additional character encoding or normalization requirement is imposed.

**Flags and access rights**

The ACE and ACL flag bits are assigned as follows, according to Darwin's [`kauth_ace` and `kauth_acl`](https://github.com/apple-oss-distributions/xnu/blob/94d3b452840153a99b38a3a9659680b2a006908e/bsd/sys/kauth.h) definitions.

| ACE flags bits | Meaning                                                                                                         |
|:---------------|:----------------------------------------------------------------------------------------------------------------|
| 0–3            | ACE kind: 1 permit, 2 deny; 3 audit and 4 alarm are defined but not implemented by the referenced XNU interface |
| 4              | Inherited                                                                                                       |
| 5              | File inheritance                                                                                                |
| 6              | Directory inheritance                                                                                           |
| 7              | Limited inheritance                                                                                             |
| 8              | Inherit only                                                                                                    |
| 9–10           | Audit success/failure (defined but not implemented by the referenced XNU interface)                             |

| ACL flags bits | Meaning                  |
|:---------------|:-------------------------|
| 0–15           | Filesystem-private flags |
| 16             | Deferred inheritance     |
| 17             | No inheritance           |

The access mask uses the following Darwin vnode ACL rights assignments (bit positions are zero-based):

| Bit | Right                                  |
|:----|:---------------------------------------|
| 1   | Read data / list directory             |
| 2   | Write data / add file                  |
| 3   | Execute / search                       |
| 4   | Delete                                 |
| 5   | Append data / add subdirectory         |
| 6   | Delete child                           |
| 7   | Read attributes                        |
| 8   | Write attributes                       |
| 9   | Read extended attributes               |
| 10  | Write extended attributes              |
| 11  | Read security                          |
| 12  | Write security                         |
| 13  | Take ownership                         |
| 20  | Synchronize (Windows interoperability) |
| 21  | Generic all                            |
| 22  | Generic execute                        |
| 23  | Generic write                          |
| 24  | Generic read                           |

All three flag/mask fields retain their full 32-bit widths. Generic rights are representable without requiring expansion in the archive. Filesystem-private bits and unknown ACE kinds, flags and rights are preserved without assigning portable meanings to them. Unlisted bits are uninterpreted by this version; vnode action modifiers are not assigned ACL right semantics merely because XNU defines them. The reference to XNU does not automatically assign meaning to future additions.

The number of ACEs is limited by the chunk length and the reservation of the absence sentinel, not by a platform-specific ACL entry limit.

**Relationship to `fMOd` and owner information**

Darwin ACLs and POSIX mode bits can participate in the same authorization decision. The ACL does not replace the nine permission bits recorded by `fMOd` in the manner of a POSIX.1e access ACL. Both are independently meaningful. No requirement to derive or validate one from the other is introduced.

File owner and group UUIDs are distinct from ACE principal UUIDs and are outside this payload. Existing owner information chunks remain independent of `aCLS`.

### 4.3. Summary of standard chunks

This table summarizes some properties of the standard chunk types.

Critical chunks

| Name | Multiple in Archive | Multiple in Entry | Optional | Ordering constraints               |
|:----:|:-------------------:|:-----------------:|:--------:|:-----------------------------------|
| AHED |         No          |        N/A        |    No    | Must be first                      |
| FHED |        Yes          |        No         |   Yes    | Must start an entry                |
| PHSF |        Yes          |        No         |   Yes    | Before FDAT or SDAT if used        |
| FDAT |        Yes          |       Yes         |   Yes    | Multiple FDATs must be consecutive |
| FEND |        Yes          |        No         |   Yes    | Must end an entry                  |
| SHED |        Yes          |        No         |   Yes    | Must start an Solid mode data      |
| SDAT |        Yes          |       Yes         |   Yes    | Multiple SDATs must be consecutive |
| SEND |        Yes          |        No         |   Yes    | Must end an Solid mode data        |
| ANXT |         No          |        N/A        |   Yes    |                                    |
| AEND |         No          |        N/A        |    No    | Must be last                       |

Ancillary chunks

| Name  | Multiple in Archive | Multiple in Entry | Optional | Ordering constraints                          |
|:-----:|:-------------------:|:-----------------:|:--------:|:----------------------------------------------|
| cTIM  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| mTIM  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| aTIM  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| cTNS  |        Yes          |        No         |   Yes    | Must accompany `cTIM`, between `FHED`–`FEND` |
| mTNS  |        Yes          |        No         |   Yes    | Must accompany `mTIM`, between `FHED`–`FEND` |
| aTNS  |        Yes          |        No         |   Yes    | Must accompany `aTIM`, between `FHED`–`FEND` |
| fPRM  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| xATR  |        Yes          |       Yes         |   Yes    | Between `FHED` and `FEND`                    |
| fLTP  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fSIZ  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fUId  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fGId  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fONm  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fGNm  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fOSi  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fGSi  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| fMOd  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |
| aCLS  |        Yes          |        No         |   Yes    | Between `FHED` and `FEND`                    |

### 4.4. Additional chunk types

Additional public PNA chunk types are defined in the document "Extensions to the PNA 0.0 Specification, Version 0.0.0" [PNA-EXTENSIONS]. Chunks described there are expected to be less widely supported than those defined in this specification. However, application authors are encouraged to use those chunk types whenever appropriate for their applications. Additional chunk types can be proposed for inclusion in that list by contacting the PNA specification maintainers at @Portable-Network-Archive on GitHub.

New public chunks will be registered only if they are of use to others and do not violate the design philosophy of PNA. Chunk registration is not automatic, although it is the intent of the authors that it be straightforward when a new chunk of potentially wide application is needed. Note that the creation of new critical chunk types is discouraged unless absolutely necessary.

Applications can also use private chunk types to carry data that is not of interest to other applications. See Recommendations for Encoders: Use of private chunks.

Decoders must be prepared to encounter unrecognized public or private chunk-type codes. Unrecognized chunk types must be handled as described in Chunk naming conventions.
