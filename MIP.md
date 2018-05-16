**MIP** (_Madd Installation Package_) is a file format used to store packages for installation by the Glidix Package Manager. These files are archives which store the files to be installed, as well as metadata such as package name, version, and dependencies. MIP files are compressed.

# File layout
MIP is a compressed file, which begins with the _MIP Header_:

```c
typedef struct
{
  char mhMagic;     /* "MIP" */
  uint8_t mhFlags;
} MIPHeader;
```

The `mhMagic` field is simply set to the ASCII string "MIP". The `mhFlags` field specifies a list of required _compressor suites_ to decode this file. Bit 7 (mask `0x80`) must _always_ be set. For this specification, all other bits must be clear, indicating that only the "basic" compression suite is in use.

The header is immediately followed by a list of "coding blocks". Each blocks is the compressed version of a "source block", with each source block being a maximum of 64KB in size. A coding block has the following format:

```
<CodingBlock> ::= <CompressionType> <BlockSize> <BlockData>
```

`CompressionType` is a single byte, indicating which compression algorithm is in use for this block. `BlockSize` is a variable-length value describing how many bytes are in the block; this is encoded in Big Endian, 7 bits per byte, with the top bit being set (1) if there are more bytes, or 0 if no more bytes. In other words, to decode it:

```c
uint64_t blockSize = 0;
uint8_t c;

do
{
  c = getNextByte();
  blockSize = (blockSize << 7) | (c & 0x7F);
} while (c & 0x80);
```

Finally, `BlockData` is the actual compressed data; `BlockSize` is the size of `BlockData` in bytes (i.e. _excluding_ the block header).

The interpretation of `BlockData` depends on `CompressionType`. The following sections define the currently-supported compression types.

## `00`: Raw (no compression)

In _raw_ (`00`) compression type, there is in fact no compression at all; `BlockData` is the literal uncompressed data.

## `01`: Huffman coding

The _Huffman coding_ (`01`) compression type is similar in principle to the DEFLATE algorithm but varies in implementation detail.

The `BlockData` starts with a header of 2 bytes, with the following format:

```
     7654 3210
    +----+----+
+00 | LB | SB |
    +----+----+
+01 |0000| M  |
    +----+----+
```

The values `LB` (`LookbackBits`), `SB` (`SizeBits`) and `M` must be stored for later.

This header is followed by a 'bit stream' - an array of bits. It is to be interpreted with big endian bit and byte order: that is, the top bit (mask `0x80`) of the first byte, is the first bit in the stream.

The bit stream begins with a _frequency table_. This table has 257 entries, and will be explained in detail below. Each entry decodes to 16 bits (so the frequency table is `uint16_t[257]`) and is encoded by having a run of 1's of count _q_, followed by a single 0, followed by `M` bits called _r_, decoding to `(q << M) | r`. Example:

```
[M=5]  111001011 -> (3 << 5) | (01011b)
```

Example code for decoding an entry:

```c
uint16_t q=0, r;
while (getNextBit() == 1) q++;
r = nextFewBits(M);
return (q << M) | r;
```

After 257 entries have been decoded, we have a _frequency table_ with 257, 16-bit entries, and we must now reconstruct the Huffman tree necessary to decode the rest of the bit stream.

We define an ordered list called the _min heap_, where each element (node) has a frequency, and either a value or two branches (0 and 1). When adding a new node to the min heap, it must be sorted so that lowest-frequency nodes come first; if some nodes have the same frequency, then the node that is added the latest must come first.

First, initialize the heap:

1. Add a single node with value "END" and frequency "1".
2. For every symbol in the range 0..256 inclusive, add a node with the value being the symbol, and frequency taken from the frequency table, to the min heap.

The symbol with value "256" shall henceforth be named "REPEAT".

Until there is only one node on the min heap: create a new node, set its "0" branch to the first node on the heap, then the "1" node to the next node on the heap, then remove these 2 nodes and add the new one.

The final node on the heap is called the _root node_.

Set the _current node_ to the root node. Now to decode the rest of the bit stream:

```
-Get the next bit in the stream -> B
-If there are no more bits, terminate (regardless of whether the current node is the root or not).
-Set the current node to the B branch of the current node.
-If the current node has a value:
  -If the value is END, terminate.
  -If the value is REPEAT:
    -Read the next LookbackBits bits from the stream -> Lookback
    -Read the next SizeBits bits from the stream -> Size
    -Let P be the pointer to the next byte in the output buffer
    -Let L = P - Lookback - Size
    -Copy "Size" BYTES from L and output them.
  -Otherwise:
    -Output the symbol.
-Repeat.
```

If the output exceeds 64KB, it's an error (a block can be at most 64KB). The "END" symbol does not have to be fully encoded at the end; only as much of it as will fit is necessary, because an ending of the bitstream indicates termination anyway. There _are_ allowed to be extra bits after the END symbol but their meaning is undefined.

# Payload
After the blocks have been decompressed, the resulting uncompressed data is called the _payload_. The payload starts with a 64-bit little-endian number which must be set to zero right now; in the future it'll indicate a list of required features.

Right after this payload header is a list of _records_. There are 2 types of records: control records and data records. All control records must come first, followed by all the data records; they cannot be intermixed. In fact, an "end of control area" record must be placed between them. In general, the format is as follows:

```c
typedef struct
{
  uint64_t recSize;
  uint8_t recType;
  uint8_t recData[];
} MIPRecord;
```

* `recSize` is the size of the record, in bytes, including the header.
* `recType` is the type of record. Bit 7 (mask `0x80`) is set for control records (including the "end of control area" record).
* `recData` is record-specific.

## Control records
All record type numbers are given in hexadecimal.

### `80`: Package identity

```c
typedef struct
{
  uint64_t recSize;
  uint8_t recType;             // 0x80
  uint8_t verRC;               // release candidate or 0xFF if full release or unspecified
  uint8_t verPatchLevel;       // patch level
  uint8_t verMinor;
  uint8_t verMajor;
  char pkgName[];              // package name (NOT terminated by NUL)
} MIPIdentity;
```

This record specifies the package name and version. The version bytes are ordered in such a way that they can be treated as 32-bit little-endian integer and directly compared.

### `81`: Dependency
There is a dependency record for each dependency.

```c
typedef struct
{
  uint64_t recSize;
  uint8_t recType;             // 0x81
  uint8_t verRC;               // release candidate or 0xFF if full release or unspecified
  uint8_t verPatchLevel;       // patch level
  uint8_t verMinor;
  uint8_t verMajor;
  char pkgName[];              // package name (NOT terminated by NUL)
} MIPDependency;
```
The fields are exactly the same as in identity; `pkgName` names the required package, and the version fields specify the _minimum_ version of the package required (later versions are also allowed).

### `82`: Post-installation script

The content of this record is a string specifying the full path to the file to be executed after installing this package. The current working directory will be set to the directory containing the script itself, and the script must use relative paths only; since the destination may be set to something other than the filesystem root.

### `FF`: End of control area

This record is made up of only the header, and indicates that the control area has ended; only data records are found further.

## Data records
Data records must be read during installation, in order, and actions taken for each one.

### `01`: Directory

```c
typedef struct
{
  uint64_t recSize;
  uint8_t recType;   // 0x01
  uint8_t zero;      // reserved
  uint16_t dirMode;  // access mode (usually 0755)
  char dirPath[];    // absolute path (NOT terminated by NUL)
} MIPDir;
```

This record requests the creation of a directory. If the directory already exists, do nothing. If it does not exist, create it with the access mode `dirMode`.

### `02`: Symbolic link

This record requests the creation of a symbolic link. If it already exists, do nothing. If it does not exist, create it. The header is directly followed by the absolute path to the link, followed by `\0`, and then the link contents (destination).

### `03`: File
```c
typedef struct
{
  uint64_t recSize;
  uint8_t recType;    // 0x03
  uint8_t zero;       // reserved
  uint16_t fileMode;  // access mode (usually 0644)
  char filePath[];    // absolute path (terminated by \0)
  /* \0
  char fileData[];
  */
} MIPFile;
```

This record requests the creation of a file. It the file does not exist, it is created with access mode `fileMode`, otherwise it is truncated overwritten. `filePath` is the absolute path to the file; this is followed by `\0` and then the file content.