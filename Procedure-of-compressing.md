Huffmanzip is both able to compress and decompress the certain format of files.

When run, Huffmanzip will parse the arguments it receives and, if the input is without error, choose from one of the actions: compress or decompress.

> This page does not contain a detailed description about Huffmanzip for now; it will be available after the first version of Huffmanzip releases.

## Compress

As Huffmanzip compresses, it scans the input data, analyze the frequencies of every byte, constructs a Huffman tree, calculates their Huffman codes, and writes those codes following their original order into a new file (compressed file). The program will add some metadata to provide convenience for decompressing; it will also attach the Huffman tree to the file to illustrate the corresponding relationships between the bytes and the codes.

For more information about the application of Huffman coding in this program, please refer to [Compressing using Huffman coding](https://github.com/YangHanlin/huffmanzip/wiki/Compressing-using-Huffman-coding).

For more information about the structure of storage of compressed files, please refer to [Structures of .huffmanzip files](https://github.com/YangHanlin/huffmanzip/wiki/Structures-of-.huffmanzip-files).

## Decompress

As Huffmanzip decompresses, it first scans the **file signature** in the very first of the file to make sure it is not a totally invalid Huffmanzipped file. Then, the program will read the **compressor identifier** and **compressor version** to make sure it is compatible, read and remember the sizes of **Huffman tree section** and **data section**.

After that, Huffmanzip will dive into the body of the file and parse the Huffman tree to reconstruct it. Then with the tree, the program is able to read and translate compressed data into the original data.

For more information about the structure of the compressed files, please refer to [Structures of .huffmanzip files](https://github.com/YangHanlin/huffmanzip/wiki/Structures-of-.huffmanzip-files).