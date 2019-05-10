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
| `--object FILE`  | `-o FILE`    | Specify the filename of object file (adding or removing `.huffmanzip` by default) |
| `--quiet`        | `-q`         | Suppress all warnings                                        |
| `--verbose`      | `-v`         | Verbose mode (display more information)                      |
| `--version`      | `-V`         | Display version information and exit                         |

Note that the options are all case-sensitive, and on Windows `-` cannot be replaced with `/`.

When `FILE` is not specified or specified as `-`, the program will read data from standard input.