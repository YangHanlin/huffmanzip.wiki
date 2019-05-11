Huffman code is a particular type of optimal prefix code that is commonly used in lossless data compression. That is, with Huffman coding, it is possible to replace bytes in files with their huffman codes and therefore reduce the size; it is also possible to decompress without any loss.

> This page is only a brief introduction of Huffman coding and contains information related to the application of it in this program. For a comprehensive introduction, please visit [Wikipedia](https://en.wikipedia.org/wiki/Huffman_coding).

## Huffman tree & Huffman coding

Huffman tree is (conventionally) a frequency-sorted binary tree, in which all possible characters (actually, in Huffmanzip they are only ordinary bytes) are leaves, the most frequent located on (relatively) the top, and vice versa.

Given the definition of **path** of a character (a leaf) to be **the path from the root to the leaf node**, it can be proved that, with a certain character set and the frequencies of each character, Huffman tree is the best frequency-sorted tree and has the shortest average path.

Huffman codes are based on the paths of characters (leaves) in Huffman trees. The Huffman code of a character is actually the expression of its path: with a `0` for left-side and `1` for right-side. For example, given the following Huffman tree:

![An example Huffman tree](assets/example-huffman-tree.svg)

then the Huffman code of `e` is `000`, as it is on the left-side of the left-side of the left-side of the root. The others are similar: `a` corresponds to `010`, `r` corresponds to `11000`, etc.

It is evident that the more frequently the character appears, the shorter Huffman code it will get. Therefore, by replacing the characters with their Huffman codes in the same order, compressed files are created using Huffman coding. Decompressing is as simple that replace the Huffman codes with their original characters (and it is even easier as Huffman code is a type of [prefix code](https://en.wikipedia.org/wiki/Prefix_code)).

## Huffmanzip's implementation

Huffmanzip implements one of the variants of Huffman coding, namely **[adaptive Huffman coding](https://en.wikipedia.org/wiki/Adaptive_Huffman_coding)**.