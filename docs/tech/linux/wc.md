# wc

Short for "word count". Counts the lines, words, and bytes of files, or of whatever you pipe into it.

## 1. Count everything in a file

```bash
wc file.txt
```

Output:

```text
  12  85  540 file.txt
```

The columns are always in this order: **lines**, **words**, **bytes**, file name.

## 2. Count lines only

```bash
wc -l file.txt
```

Get just the number, without the file name:

```bash
wc -l < file.txt
```

## 3. Count lines across multiple files

Prints a count per file, plus a `total` line at the end:

```bash
wc -l *.md
```

## 4. Count the output of another command

This is where `wc` is most useful:

```bash
# How many files & folders are in the current directory (excluding hidden ones):
ls | wc -l

# How many `.ts` files are in the project:
find . -name "*.ts" -not -path "*/node_modules/*" -type f | wc -l

# How many lines contain the word "error":
grep -i "error" app.log | wc -l
```

## Known flags

### `-l`

Count lines.

:::note
`wc -l` actually counts **newline characters**. If the last line of a file doesn't end with a newline, it won't be counted.
:::

### `-w`

Count words (separated by whitespace).

### `-c`

Count bytes.

### `-m`

Count characters. Differs from `-c` when the text has multi-byte characters, such as emojis or Hebrew letters.

### `-L`

Print the length of the longest line.

## Quick reference

| Goal                     | Command            |
| ------------------------ | ------------------ |
| Lines, words, and bytes  | `wc file.txt`      |
| Lines                    | `wc -l file.txt`   |
| Lines (number only)      | `wc -l < file.txt` |
| Words                    | `wc -w file.txt`   |
| Bytes                    | `wc -c file.txt`   |
| Characters               | `wc -m file.txt`   |
| Longest line             | `wc -L file.txt`   |
| Count a command's output | `command \| wc -l` |
