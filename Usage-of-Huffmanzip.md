Huffmanzip supports basic usage as follows, which is inspired by [GNU Gzip](https://www.gnu.org/software/gzip/) but still different from it.

``` shell
huffmanzip [OPTION]... [FILE]...
```

The following is a list of options supported by Huffmanzip.

| Supported option | Abbreviation | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| `--stdout`       | `-c`         | Write to standard output; often used for redirecting         |
| `--decompress`   | `-d`         | Decompress (rather than compress); when the filename of the given file ends with `.huffmanzip`, this option is implied |
| `--help`         | `-h`         | Display help information and exit                            |
| `--no-keep`      | `-k`         | Do not keep the original file; disabled by default           |
| `--output FILE`  | `-o FILE`    | Specify the filename of output file (adding or removing `.huffmanzip` by default) |
| `--quiet`        | `-q`         | Suppress all warnings                                        |
| `--verbose`      | `-v`         | Verbose mode (display more information)                      |
| `--version`      | `-V`         | Display version information and exit                         |

**Note:**

- All options are case-sensitive;

- When `FILE` is not specified or specified as `-`, the program will read from standard input;

- Multiple short options (abbreviations) can be combined, for example

  ```shell
  huffmanzip -o example.huffmanzip -k -v example.txt
  ```

  and

  ```shell
  huffmanzip -okv example.huffmanzip example.txt
  ```

  are equivalent expressions (of course, you can use corresponding long options);