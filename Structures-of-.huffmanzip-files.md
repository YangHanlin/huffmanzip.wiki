`.huffmanzip` files are compressed files created by Huffmanzip. Huffmanzip identifies the structures of `.huffmanzip` files so that they could be appropriately decompressed.

A `.huffmanzip` file can be divided into 2 sections: The header and the body. The header section saves some metadata of the compressed file, and the body stores the specialized Huffman tree for this file, as well as the compressed data itself.

## Header

The header is of fixed size 32 bytes. The header consists of several parts, as listed below:

| Offset | Size | Name                  | Description                                                  |
| ------ | ---- | --------------------- | ------------------------------------------------------------ |
| 0      | 4    | File signature        | The signature that indicates this is a `.huffmanzip` file. Always `0xaabbccdd`. |
| 4      | 8    | Compressor identifier | The identifier of the compressor. For Huffmanzip, it is `HUFFMANZ` in ASCII. |
| 12     | 4    | Compressor version    | The version number of the compressor (for verification of compatibility) in 32-bit integer. |
| 16     | 8    | Huffman tree size     | The size of the stored Huffman tree (in bytes) as a 64-bit integer. |
| 24     | 8    | Data size             | The size of the compressed data (in bytes) as a 64-bit integer. |

> [WIP] Work in progress…