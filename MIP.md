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

`CompressionType` is a single byte, indicating which compression algorithm is in use for this block. `BlockSize` is a variable-length value describing how many bytes are in the block; this is encoded in Big Endian, 7 bits per byte, with the top bit being set (1) if there are more bytes, or 0 if no more bytes. In other words, to decode it:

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

## 00: Raw (no compression)

In _raw_ (`00`) compression type, there is in fact no compression at all; `BlockData` is the literal uncompressed data.

## 01: Huffman coding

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