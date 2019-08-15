`.huffmanzip` files are compressed files created by Huffmanzip. Huffmanzip identifies the structures of `.huffmanzip` files so that they could be appropriately decompressed.

A `.huffmanzip` file can be divided into 2 sections: The header and the body. The header section saves some metadata of the compressed file, and the body stores the specialized Huffman tree for this file as well as the compressed data itself.

## Header

The header is of a fixed 32-byte size. The header consists of several parts, as listed below:

| Offset | Size | Name                  | Description                                                  |
| ------ | ---- | --------------------- | ------------------------------------------------------------ |
| 0      | 4    | File signature        | The signature that indicates this is a `.huffmanzip` file. Always `0xaabbccdd`. |
| 4      | 7    | Compressor identifier | The identifier of the compressor. For Huffmanzip, it is `HUFMANZ` in ASCII. |
| 11     | 4    | Compressor version    | The version number of the compressor (for verification of compatibility) as an unsigned 32-bit integer. |
| 15     | 8    | Huffman tree size     | The size of the stored Huffman tree (in bytes) as an unsigned 64-bit integer. |
| 23     | 8    | Data size             | The size of the compressed data (in bytes) as an unsigned 64-bit integer. |
| 31     | 1    | Last-byte mask        | A 8-bit mask to indicate the validity of each bit in the last byte of the data section. |

> Try using Huffmanzip to compress an empty file to get a `.huffmanzip` file containing only the header section.

## Body

### Huffman tree section

This section contains the data of the Huffman tree specially built for this file.

> The concrete format of this section is yet to be decided.

### Data section

This section contains the compressed data itself, i.e. the raw Huffman codes corresponding to the original bytes in the same order.

> Bits in this section are not aligned. That is to say, there is no space before or between the Huffman codes. For instance, there is the original file:
>
> ```
> huffhuffhuff
> ```
>
> Given the Huffman codes for `h`, `u` and `f` to be respectively `00`, `01` and `1`, the compressed data will be (the last 6 bits mean nothing but a way to fill the space after the codes):
>
> ```
> 0001 1100 0111 0001 1100 0000
> ```
>
> rather than
>
> ```
> 0000 0000 0000 0001 0000 0001 0000 0001
> 0000 0000 0000 0001 0000 0001 0000 0001
> 0000 0000 0000 0001 0000 0001 0000 0001
> ```
>
> (it is clear that this method does not reduce the file size, and mixes `u` and `f`)

