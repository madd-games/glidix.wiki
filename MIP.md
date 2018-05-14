**MIP** (_Madd Installation Package_) is a file format used to store packages for installation by the Glidix Package Manager. These files are archives which store the files to be installed, as well as metadata such as package name, version, and dependencies. MIP files are compressed.

# File layout
MIP is a compressed file, which begins with the _MIP Header_:

```c
typedef struct
{
  char mhMagic;     /* "MIP */
  uint8_t mhFlags;
} MIPHeader;
```

The `mhMagic` field is simply set to the ASCII string "MIP". The `mhFlags` field specifies a list of required _compressor suites_ to decode this file. Bit 7 (mask `0x80`) must _always_ be set. For this specification, all other bits must be clear, indicating that only the "basic" compression suite is in use.

The header is immediately followed by a list of "coding blocks". Each blocks is the compressed version of a "source block", with each source block being a maximum of 64KB in size. A coding block has the following format:

```
<CodingBlock> ::= <CompressionType> <BlockSize> <BlockData>
```

`CompressionType` is a single byte, indicating which compression algorithm is in use for this block. `BlockSize` is a variable-length value describing how many bytes are in the block; this is encoded in Big Endian, 7 bits per byte, with th etop bit being set (1) if there are more bytes, or 0 if no more bytes. In other words, to decode it:

```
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