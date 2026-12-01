# Access control lists (`aCLS`) — Draft

## Status

Candidate specification for PNA 0.0. The chunk type and public Format IDs are proposed allocations, not yet registered assignments. This revision incorporates the agreed wire-format decisions; it is not a final adoption.

This document specifies the representation of recorded ACL data and its meaning, not acquisition completeness, principal resolution, cross-model conversion, or filesystem application. The retention of Windows owner/group defaulted control bits assumes the pending native validation succeeds; see the non-normative review note in section 8.

## 1. `aCLS` Access control list

The `aCLS` chunk records access control metadata associated with an entry. It is public, ancillary, and unsafe to copy (see [Chunk naming conventions](../file_structure/index.md#36-chunk-naming-conventions)). Its data is not required to decode the entry contents.

| Field | Size | Description |
|:------|-----:|:------------|
| Format ID | 2 bytes | Unsigned ACL format identifier |
| Payload | n bytes | Representation defined by the Format ID |

The enclosing PNA chunk length determines the payload length; there is no additional shared length, version, or flags field. The Format ID uses network byte order. A model-specific payload follows its own specified byte order; in particular, a referenced external binary representation is not implicitly byte-swapped to network byte order.

### 1.1. Occurrence and placement

- `aCLS` is optional and may appear at most once in an entry.
- It may appear anywhere between `FHED` and `FEND`, with no ordering dependency on other ancillary chunks. Existing critical-chunk ordering constraints, including consecutive `FDAT` chunks, still apply.
- The same rules apply to the entries embedded in a solid stream (`SDAT`). `aCLS` is not metadata of the enclosing solid entry itself.
- The common format does not restrict `FHED.Entry kind`. Individual ACL formats may have semantic limitations. For a symbolic link, the ACL describes the link itself, not its target. For hard links that share an underlying object, the ACL concerns that shared object. The PNA directory-hard-link representation also covers native directory links such as NTFS junctions (see section 4.2.4.1 of the chunk specifications); the ACL describes the object represented by the entry, without imposing target traversal. Conflicting metadata on entries referring to one object is not a wire-format error; reconciliation is implementation policy.
- Absence of `aCLS` means no ACL is recorded by this chunk, not that the source object's ACL was empty or nonexistent.
- Within a payload, absence, empty ACLs and other states are defined by the particular ACL model. A component with no recorded ACL data makes no assertion about acquisition success or the completeness of the source ACL. No per-component acquisition marker or separate deletion instruction is encoded.

Proposed addition to the summary of standard chunks (section 4.3):

| Name | Multiple in Archive | Multiple in Entry | Optional | Ordering constraints |
|:----:|:-------------------:|:-----------------:|:--------:|:---------------------|
| aCLS | Yes | No | Yes | Between `FHED` and `FEND` |

### 1.2. Format identifiers

A Format ID identifies both an ACL model and an encoding of that model. An incompatible encoding revision requires a different public Format ID; an existing public ID must not be redefined.

| Value | Format |
|:------|:-------|
| `0x0000` | Reserved (invalid Format ID) |
| `0x0001` | POSIX.1e ACL v1 |
| `0x0002` | PNA Extended NFSv4 ACL v1 |
| `0x0003` | Windows NT ACL v1 |
| `0x0004` | Darwin ACL v1 |
| `0x0005` | PNA Extended NFSv4.1 ACL v1 |
| `0x0006`–`0x7FFF` | Reserved for future public formats |
| `0x8000`–`0xFFFF` | Private formats |

Private format meanings are defined by agreement among participating implementations. Private values are not globally unique; the specification does not establish a collision-avoidance mechanism. An implementation must not infer a private format's meaning merely from an unfamiliar identifier.

### 1.3. Unknown and malformed data

An `aCLS` chunk shorter than two bytes cannot contain a Format ID. A reserved invalid identifier, a duplicate `aCLS`, or an invalid payload of a supported format is an ACL metadata error. Whether to continue decoding an entry follows the general ancillary-chunk error handling policy; such an error need not be fatal to extraction of entry contents.

An unknown nonzero Format ID does not by itself make an archive invalid. Its payload is opaque. Implementations may ignore it or preserve it without interpretation. Editors handling an unsupported format should treat it as an unrecognized unsafe-to-copy chunk under [Chunk Ordering Rules](../chunk_ordering_rules/index.md), including the restrictions on changes to critical chunks. Unknown ACL information must not be mistaken for an empty ACL.

Unknown semantic values within a known, structurally defined field are not malformed merely because their meaning is unknown. Retain them without assigning an interpretation when preserving the ACL. An unknown layout discriminator for which no field boundaries are defined prevents interpretation of the affected payload; it must not be guessed or treated as a known arm. Explicit structural restrictions in each format still apply.

A known format's payload is bounded by the enclosing chunk; the payload must not be parsed into another chunk. Counts, lengths, and arithmetic must be checked against available data. Implementation resource limits and error-reporting policy are distinct from the wire format.

### 1.4. Relationship to ownership and mode

The ACL describes rules for an entry; it does not redefine the entry's owner or owning group. Owner facets (`fUId`, `fGId`, `fONm`, `fGNm`, `fOSi`, `fGSi`) remain responsible for ownership metadata. Special principals that denote an object's owner or owning group are relative references to that object. Owner facets need not be present for the ACL payload to be structurally valid. Named principals within an ACL are independent of the entry's ownership facets.

The ACL and `fMOd` describe permission information according to their respective models. The special mode bits (set-user-ID, set-group-ID and sticky) in `fMOd` remain independent information. An audit-only component does not replace ordinary access permissions. Model-specific relationships are given below; this specification does not prescribe a restoration precedence.

An inconsistency between independent ancillary chunks does not make the ACL encoding malformed. An editor that does not understand an ACL may legally modify another ancillary chunk without updating the ACL; the format must remain interpretable afterward. Diagnostics, strict restoration, and best-effort behavior are implementation policy.

ACL information may also occur in `xATR`, AppleDouble data, or legacy private chunks. Their coexistence or disagreement with `aCLS` is not a structural violation. This specification neither prohibits duplication nor mandates precedence among these representations.

## 2. POSIX.1e ACL v1 (`0x0001`)

The payload represents the POSIX.1e access ACL and default ACL independently. All integers are unsigned and encoded in network byte order. Fields are packed without alignment padding.

| Field | Size | Description |
|:------|-----:|:------------|
| Access entry count | 4 bytes | Number of ACEs in the access ACL |
| Access entries | variable | That number of POSIX ACEs |
| Default entry count | 4 bytes | Number of ACEs in the default ACL |
| Default entries | variable | That number of POSIX ACEs |

Each count is zero or at least three. Zero means that no ACL entries of the corresponding component are recorded; nonzero counts describe a POSIX.1e ACL satisfying section 2.2. A zero count does not assert acquisition completeness or prescribe clearing a destination ACL. Both counts may be zero. Default ACLs have directory-specific semantics. The payload contains no trailing fields or bytes.

### 2.1. POSIX ACE

| Field | Size | Description |
|:------|-----:|:------------|
| Tag | 1 byte | Entry type |
| Permissions | 1 byte | POSIX read/write/execute bits |
| Qualifier | 8 bytes, conditional | UID or GID |
| Name length | 2 bytes, conditional | Length of Name in bytes |
| Name | n bytes, conditional | Principal name bytes |

The Qualifier, Name length, and Name fields are present only for `USER` and `GROUP` tags. No placeholder qualifier or name fields occur for other tags.

| Tag value | Meaning | Additional fields |
|:---------:|:--------|:------------------|
| 0 | `USER_OBJ` | None |
| 1 | `USER` | UID, name length, name |
| 2 | `GROUP_OBJ` | None |
| 3 | `GROUP` | GID, name length, name |
| 4 | `MASK` | None |
| 5 | `OTHER` | None |

The Permissions byte uses bit 2 for read, bit 1 for write, and bit 0 for execute/search. Bits 3–7 are reserved and must be zero in this format. Tags other than 0–5 and nonzero reserved bits do not have defined POSIX.1e v1 representations.

The qualifier is a numeric UID for `USER` or numeric GID for `GROUP`. The name, when present, is an alternative representation of the same principal. Its length counts bytes, not characters; a length of zero denotes no name. The bytes are subject to the principal-name representation of the ACL model and environment; PNA does not impose UTF-8, another character encoding, or normalization. The optional name facet is bounded by its 16-bit length field (65535 bytes). No name-to-ID lookup, priority, or identity mapping method is specified. The numeric qualifier is mandatory for these tags; zero is an ordinary numeric value, not a missing-value sentinel.

`USER_OBJ` and `GROUP_OBJ` refer to the object's owner and owning group, respectively, without embedding their identifiers.

### 2.2. ACL validity and interpretation

Each nonempty access ACL and each nonempty default ACL is interpreted independently under POSIX.1e ACL semantics. Each contains exactly one `USER_OBJ`, `GROUP_OBJ`, and `OTHER` ACE; at most one `MASK`; and no duplicate numeric qualifiers within the same named tag. A `MASK` is required if a `USER` or `GROUP` ACE is present. A mask without named ACEs is permitted. Numeric UID and GID are distinct identifier classes. ACE order is not significant; decoders must not require a canonical order.

A default ACL describes inheritance for newly created objects, not ordinary access to the containing directory. A nonempty default ACL on an object for which the model does not define default ACLs is a contextual applicability issue, not a restriction on entry kind in the binary format.

### 2.3. Relationship to `fMOd`

In a nonempty access ACL, the nine ordinary POSIX permission bits correspond to the ACL entries as follows. Owner bits correspond to `USER_OBJ`; group-class bits correspond to `MASK` when present, otherwise `GROUP_OBJ`; other bits correspond to `OTHER`. The special mode bits are not encoded in the ACL. Disagreement with the `fMOd` ordinary bits does not invalidate the wire representation of either chunk.

### 2.4. Encoder recommendations (non-normative)

An encoder may omit a redundant ACL where the basic three-entry access ACL is represented entirely by `fMOd` and no default ACL exists. This is not a condition of file-format validity. The encoder's selection of which metadata to record is outside the binary contract. To preserve additional ACL semantics, it is recommended not to discard explicit masks, named entries, or a default ACL when recording ACL metadata.

When producing both representations together, it is recommended to emit consistent ordinary mode bits. A deterministic ACE order may be used: `USER_OBJ`, named `USER` by UID, `GROUP_OBJ`, named `GROUP` by GID, `MASK` if present, `OTHER`. This is not a decoder constraint. The method of acquiring names and IDs, and the restoration policy, are not specified.

## 3. PNA Extended NFSv4 ACL v1 (`0x0002`)

This format is based on the ACL model described in [RFC 8881, section 6](https://datatracker.ietf.org/doc/html/rfc8881#section-6) and its NFSv4 predecessor [RFC 7530](https://datatracker.ietf.org/doc/html/rfc7530). It uses [RFC 4506](https://www.rfc-editor.org/rfc/rfc4506.html) XDR, with the PNA-specific principal representation and inherited-ACE extension defined below. It is not byte-compatible with the standard NFS ACL attribute.

The payload consists of a variable-length array of PNA NFS ACEs. The unsigned 32-bit count precedes the array. XDR alignment is relative to the beginning of the payload immediately after the two-byte Format ID, with no padding between the ID and the payload. XDR lengths are measured in bytes for variable-length opaque UTF-8 fields; XDR padding bytes are zero. All XDR integers use network byte order. The payload is fully consumed by the defined representation.

### 3.1. Common ACE and principal representation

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

`numeric_id` uses XDR optional-data encoding (a 32-bit boolean discriminator, followed by a 64-bit unsigned integer only if present). The name field is always encoded; a zero-length name means no name. A principal must have at least one of numeric ID and nonempty name. A zero numeric ID is not a missing-value sentinel. No domain qualification or resolution order is required; when both facets are present they describe one principal. `ACE4_IDENTIFIER_GROUP` distinguishes named users from named groups. The two union arms distinguish reserved special principals from ordinary principal names.

The special arm represents special identifiers from RFC 8881 §6.2.1.5, including `OWNER@`, `GROUP@`, `EVERYONE@`, `INTERACTIVE@`, `NETWORK@`, `DIALUP@`, `BATCH@`, `ANONYMOUS@`, `AUTHENTICATED@`, and `SERVICE@`. `ACE4_IDENTIFIER_GROUP` has no meaning for special principals. Owner/group special principals do not duplicate the entry's owner facets. `EVERYONE@` is not the POSIX `OTHER` principal.

### 3.2. ACE semantics

| Type | Value |
|:-----|:------|
| ALLOW | 0 |
| DENY | 1 |
| AUDIT | 2 |
| ALARM | 3 |

The access mask and flag assignments are those of RFC 8881 §6.2.1.3 and §6.2.1.4. Unlike the RFC's legacy `acl` attribute, PNA permits `ACE4_INHERITED_ACE` (`0x00000080`) in this format, retaining its meaning as an inherited ACE. This exception permits recording local NFSv4-style ACLs that expose that information. It does not change the NFS protocol.

ACE order is significant and is part of the represented ACL. Repeated principals and ACEs are allowed. An array of zero ACEs denotes an explicitly recorded empty ACL, not an absent ACL.

Unknown mask and flag bits remain representable at the binary level; this draft assigns no meaning to them. They must not be silently interpreted as defined permissions. Unknown ACE types and unrecognized special identifiers with a defined wire layout remain representable and uninterpreted. XDR padding bytes must be zero; the optional-data discriminator must be 0 or 1. An unassigned principal union discriminator has no defined arm layout and cannot be interpreted as a known ACE. Whether a particular operating system or server accepts any ACL is not a binary validity condition.

## 4. PNA Extended NFSv4.1 ACL v1 (`0x0005`)

This format represents the NFSv4.1 DACL and SACL with independent ACL-wide flags, using the same ACE extension and XDR encoding rules as section 3. It is based on RFC 8881 §6.2.2, §6.2.3 and §6.4.3.2; it is not byte-compatible with the standard NFS attribute encodings.

| Field | Size | Description |
|:------|-----:|:------------|
| DACL flags | 4 bytes | DACL-wide flags |
| DACL ACE count | 4 bytes | DACL ACE count or absence sentinel |
| DACL ACEs | variable | DACL ACEs, if any |
| SACL flags | 4 bytes | SACL-wide flags |
| SACL ACE count | 4 bytes | SACL ACE count or absence sentinel |
| SACL ACEs | variable | SACL ACEs, if any |

The DACL always precedes the SACL. Both pairs of flags and count fields are always present, in network byte order. ACEs have the `pna_nfsace4` encoding from section 3.1, with XDR alignment relative to the beginning of the payload.

For either component:

| ACE count | Meaning |
|:----------|:--------|
| `0xFFFFFFFF` | No ACL for this component is represented; no ACE records follow |
| `0` | Empty ACL |
| Other values | Number of ACE records that follow |

The absence sentinel is a PNA extension, not an NFS protocol array length. It cannot collide with a realizable ACE count within a PNA chunk. The flags field is retained at its full width even for the absence sentinel; no additional meaning or restriction is assigned to flags in that state. Either or both components may use the sentinel. No assertion about acquisition completeness is encoded.

The ACL-wide flag values are those of RFC 8881 §6.4.3.2:

| Flag | Value |
|:-----|:------|
| `ACL4_AUTO_INHERIT` | `0x00000001` |
| `ACL4_PROTECTED` | `0x00000002` |
| `ACL4_DEFAULTED` | `0x00000004` |

Known ACE types in DACL are ALLOW and DENY; known ACE types in SACL are AUDIT and ALARM. An ACE with a known type belonging to the other component is not valid in this representation. Unknown types with the defined ACE layout are retained without assigning them known semantics or moving them between components. ACE order and flags are independent for each component. Unknown flag bits are representable; their meanings are not assigned by this version. The entire payload is consumed by the defined fields.

### 4.1. Relationship to `fMOd` (both NFSv4 formats)

Ordinary access permissions are described by the combined NFSv4 ACL or by the NFSv4.1 DACL when present. A SACL alone describes auditing/alarm rules and does not supersede ordinary permissions. The special POSIX mode bits remain separate `fMOd` information. No POSIX.1e-specific one-to-one relationship between ACEs and ordinary mode bits is imposed on either NFSv4 format. Inconsistency is not a structural violation of the ACL payload. See RFC 8881 §6.3–6.4 for the model's mode interaction.

## 5. Windows NT ACL v1 (`0x0003`)

This format uses a Microsoft self-relative security descriptor to record DACL and SACL information without embedding the object's owner and primary group identities. It is not intended to preserve the entire original security descriptor byte for byte.

### 5.1. Payload

| Field | Type | Description |
|:------|:-----|:------------|
| security_descriptor | bytes | Native self-relative security descriptor, in its original external encoding |

The descriptor starts immediately after the Format ID. It uses the revision 1 [MS-DTYP security descriptor](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-dtyp/7d4dac05-9cef-4563-a058-f108abecce1d) layout with the self-relative control bit set. Offsets are relative to the beginning of the descriptor, not the Format ID. The native representation is little-endian except for fields with separately defined encodings, such as SID identifier authorities.

The Owner and Group offsets must be zero; the corresponding identities are not embedded in the payload. Owner facets in PNA are independent. Preserve the descriptor's CONTROL bits, including `SE_OWNER_DEFAULTED` and `SE_GROUP_DEFAULTED`, and its second header byte (including resource-manager control information when applicable). No bit is cleared solely because the owner or group offset is zero. When a component is omitted from a partial record, its PRESENT bit and offset describe the recorded descriptor rather than the unrecorded source component; other control information is retained without normalizing it merely to satisfy an application API. This ACL projection is not required to satisfy the owner/group presence requirements of a complete descriptor for a particular Windows operation.

The fixed header is 20 bytes. A nonzero ACL offset must be aligned to four bytes, be outside the header, and identify an ACL contained within the descriptor. ACL headers, declared sizes, ACE counts and ACE sizes must be consistent with the contained data. ACE sizes must include their headers, respect the native four-byte alignment and remain inside the declared ACL bounds. Native ACL padding is not interpreted as additional ACEs. No fixed ordering of the offset targets is imposed.

### 5.2. ACL states

For each DACL or SACL, the native PRESENT bit and offset define the represented state:

| PRESENT bit | ACL offset | Meaning |
|:------------|:-----------|:--------|
| 0 | 0 | Absent ACL in the recorded descriptor |
| 1 | 0 | NULL ACL |
| 1 | nonzero | Present ACL (empty if its ACE count is zero) |

A nonzero offset with PRESENT clear is inconsistent with this representation. Absent, NULL and empty are distinct native states; in particular, a NULL DACL and an empty DACL have different access-check semantics. Absent does not assert source acquisition completeness. Both components may be absent. The other CONTROL bits retain their native meanings where applicable; the format does not require a particular filesystem to reproduce every control bit or construction state.

There is no independent component bitmap, category bitmap or acquisition-completeness marker. An encoder may record a DACL, a SACL, both, or the representable subset of native ACL information that it has chosen to record. A SACL containing only some categories of ACEs does not assert that unrepresented categories were absent from the source. No category-clearing operation is implied by the absence of an ACE. Selection of restoration operations is outside this wire format.

### 5.3. Native ACEs and semantics

DACL ACEs record discretionary access rules. SACL ACEs include auditing, integrity labels and other system security information; a SACL is not an audit log. Preserve native ACL and ACE formats, SID representations, ACE order, object GUIDs, application/callback data, and inheritance information. Unknown ACE data can be retained opaquely within structurally valid native boundaries without implying that the ACE can be interpreted or applied.

The descriptor may be reconstructed with owner and group identities obtained from other PNA chunks. Those chunks are not required for structural validity of the ACL payload. The reconstruction and application of a descriptor are implementation concerns.

## 6. Darwin ACL v1 (`0x0004`)

This format extends the Darwin `kauth_acl` and `kauth_ace` representation with additional principal identity facets. It is not the complete native `kauth_filesec` blob. In particular, it does not include the native magic number or the file's owner and group UUIDs. Owner information remains separate; dedicated owner/group UUID chunks are a separate design topic.

### 6.1. Payload

All multibyte integers use network byte order. Fields are serialized consecutively without implicit alignment or padding.

| Field | Type | Description |
|:------|:-----|:------------|
| ace_count | u32 | Number of ACEs, or `0xFFFFFFFF` (no ACL) |
| acl_flags | u32 | ACL-wide flags |
| aces | DarwinAce[] | Ordered ACE records; omitted when ace_count is `0xFFFFFFFF` |

The representation distinguishes three cases:

- Absence of the `aCLS` chunk: ACL information was not recorded.
- `ace_count = 0xFFFFFFFF`: absence of an ACL is explicitly recorded.
- Any other count: an ACL is recorded, including an empty ACL when the count is zero.

The sentinel is based on the Darwin `KAUTH_FILESEC_NOACL` constant. The fixed header is retained even when the sentinel is used; all ACL flags values are permitted and have no assigned ACL semantics in that state. The sentinel is never interpreted as an array length. For other counts, the payload contains exactly that number of ACE records. No trailing data is permitted.

### 6.2. ACE representation

| Field | Type | Description |
|:------|:-----|:------------|
| uuid | 16 bytes | Principal UUID in native external byte order |
| flags | u32 | ACE kind and flags |
| access_mask | u32 | Darwin vnode access rights |
| principal_kind | u8 | Principal kind |
| id_present | u8 | Numeric ID presence indicator |
| numeric_id | u64 (conditional) | Numeric UID or GID, present only when indicated |
| name_length | u16 | Length in bytes of the optional name |
| name | name_length bytes | Principal name bytes; zero length denotes no name |

The leading UUID, flags, and access mask correspond to the native external ACE representation. The remaining fields are PNA extensions. ACE order is meaningful and is retained.

Principal kinds:

| Value | Meaning |
|:------|:--------|
| 0 | Unknown |
| 1 | User |
| 2 | Group |

The encoding for `id_present` is 0 (absent) or 1 (present). Other values have no defined layout. The UUID is required; numeric ID and name are independently optional for every principal kind, including Unknown. A numeric ID for a known user or group is a UID or GID, respectively. No UID/GID class is implied by an Unknown principal kind. Unassigned principal kind values retain the same field layout and may be preserved uninterpreted.

The identity facets describe the same principal. Identity resolution, lookup order, and the choice of facets used when restoring the ACL are not specified. Names retain the bytes of the applicable principal-name representation; PNA imposes no additional character encoding or normalization constraint. The optional name facet is bounded by its 16-bit length field (65535 bytes).

### 6.3. Flags and access rights

The draft uses the bit assignments of Darwin's `kauth_ace` and `kauth_acl` rather than translating them to NFSv4 or POSIX.1e values. The following assignments are documented by XNU.

| ACE flags bits | Meaning |
|:---------------|:--------|
| 0–3 | ACE kind: 1 permit, 2 deny; 3 audit and 4 alarm are defined but not implemented by the referenced XNU interface |
| 4 | Inherited |
| 5 | File inheritance |
| 6 | Directory inheritance |
| 7 | Limited inheritance |
| 8 | Inherit only |
| 9–10 | Audit success/failure (defined but not implemented by the referenced XNU interface) |

| ACL flags bits | Meaning |
|:---------------|:--------|
| 0–15 | Filesystem-private flags |
| 16 | Deferred inheritance |
| 17 | No inheritance |

The access mask uses the following Darwin vnode ACL rights assignments (bit positions are zero-based):

| Bit | Right |
|:----|:------|
| 1 | Read data / list directory |
| 2 | Write data / add file |
| 3 | Execute / search |
| 4 | Delete |
| 5 | Append data / add subdirectory |
| 6 | Delete child |
| 7 | Read attributes |
| 8 | Write attributes |
| 9 | Read extended attributes |
| 10 | Write extended attributes |
| 11 | Read security |
| 12 | Write security |
| 13 | Take ownership |
| 20 | Synchronize (Windows interoperability) |
| 21 | Generic all |
| 22 | Generic execute |
| 23 | Generic write |
| 24 | Generic read |

All three flag/mask fields retain their full 32-bit widths. Generic rights are representable without requiring expansion in the archive. Filesystem-private bits and unknown ACE kinds, flags and rights are preserved without assigning portable meanings to them. Unlisted bits are uninterpreted by this version; vnode action modifiers are not assigned ACL right semantics merely because XNU defines them. The reference to XNU does not automatically assign meaning to future additions.

No platform-specific maximum ACE count is imposed by the draft wire layout beyond the enclosing chunk size and sentinel reservation.

### 6.4. Relation to mode and owner information

Darwin ACLs and POSIX mode bits can participate in the same authorization decision. The ACL does not replace the nine permission bits recorded by `fMOd` in the manner of a POSIX.1e access ACL. Both are independently meaningful. No requirement to derive or validate one from the other is introduced.

File owner and group UUIDs are distinct from ACE principal UUIDs and are outside this payload. Existing owner information chunks remain independent of `aCLS`.

## 7. General implementation recommendations (non-normative)

These recommendations are not additional wire-format validity constraints.

- Preserve the recorded model and meaningful ACL information when practicable. Do not mistake representation, acquisition completeness, and successful application for the same guarantee. Equivalent effective permissions in a different environment cannot be guaranteed merely by copying the representation.
- Identity lookup (including numeric versus name-based lookup), cross-model conversion, ACL acquisition, and filesystem application are implementation concerns. A model-specific storage structure should not force a shared principal-resolution policy.
- Avoid silently treating an absent representation or unsupported ACL information as an empty ACL. Account for inherited permissions, ownership changes, and permission-setting operations that can change an ACL. Report loss of semantics according to the application's chosen policy.
- Existing security considerations for unauthenticated ancillary metadata apply, including [§12.4.1](../recommendations_for_decoders/index.md#1241-unauthenticated-metadata). In per-entry mode, ACL metadata is not encrypted or authenticated merely because file contents are encrypted; authenticated encryption of the enclosing solid stream can protect embedded metadata.
- Legacy CLI private chunks `faCl` and `faCe` are not standardized by this draft. Migration or read compatibility is an implementation matter; information already lost in an old encoding cannot be reconstructed by conversion.

## 8. Review status (non-normative)

The candidate incorporates the agreed representation choices: no acquisition-completeness fields, native ACL states retained, independent metadata chunks, 64-bit numeric identity facets, model-specific name encodings, and opaque preservation of structurally defined unknown semantic values.

Windows owner/group defaulted control-bit retention is conditional on the outstanding native validation of an owner/group-free descriptor and recombination with separately stored SIDs. For this candidate, success of that validation is assumed at the user's direction, not asserted as observed. The experimental implementation and fixtures for the earlier draft layout do not establish round-trip verification of the revised layout.

Actual OS application, unsupported native setters, privilege constraints, editor behavior, encryption and product-wide CI are not wire-format adoption gates. Dedicated owner/group UUID chunks remain a separate design topic. Public registration and integration into the standard chunk list require the final adoption decision.

## References

- [PNA §3.5–3.6, File structure](../file_structure/index.md)
- [PNA §4, Chunk specifications](../chunk_specifications/index.md)
- [PNA §9, Chunk ordering rules](../chunk_ordering_rules/index.md)
- [PNA §11–12, Encoder and decoder recommendations](../recommendations_for_encoders/index.md)
- [Linux acl(5), POSIX access control lists](https://man7.org/linux/man-pages/man5/acl.5.html) (informative)
- [RFC 4506, XDR: External Data Representation Standard](https://www.rfc-editor.org/rfc/rfc4506.html)
- [RFC 7530, Network File System (NFS) Version 4 Protocol](https://www.rfc-editor.org/rfc/rfc7530.html)
- [RFC 8881, Network File System (NFS) Version 4 Minor Version 1 Protocol](https://datatracker.ietf.org/doc/html/rfc8881)
- [Microsoft MS-DTYP, SECURITY_DESCRIPTOR](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-dtyp/7d4dac05-9cef-4563-a058-f108abecce1d)
- [Microsoft GetSecurityInfo](https://learn.microsoft.com/en-us/windows/win32/api/aclapi/nf-aclapi-getsecurityinfo), [SetSecurityInfo](https://learn.microsoft.com/en-us/windows/win32/api/aclapi/nf-aclapi-setsecurityinfo)

- [Apple XNU, kauth.h](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/sys/kauth.h) (informative; the bit assignments for this format are fixed in section 6.3)
- [Apple Libc, acl_translate.c](https://github.com/apple-oss-distributions/Libc/blob/main/posix1e/acl_translate.c) (informative)
- [Microsoft SECURITY_INFORMATION](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-information)
- [Microsoft MS-FSA §2.1.5.14](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fsa/0a9f223c-b258-4f61-8b59-92f970341400)
