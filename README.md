# numii

Interactive wrapper for [numi-cli](https://github.com/nikolaeu/numi) smart calculator.

## Install

```bash
brew install itouuuuuuuuu/tap/numii
```

## Usage

### Single expression

```bash
numii "2+3"        # => 5
numii "20% of 150" # => 30
numii "$100 in JPY"
```

### With options

```bash
numii -c "2+3"      # Calculate and copy result to clipboard
numii -p 20 "pi"    # Set precision to 20 digits
```

### Interactive mode

```bash
numii
```

```
Numi Interactive Mode (type 'exit' or Ctrl+D to quit, 'copy'/'cp' to copy last result, 'ans' for last result)

> 2+3
5
> 20% of 150
30
> ans * 2
60
> copy
Copied: 60
> exit
```

### Piped input

```bash
printf '2+3\nans * 2\n' | numii
# => 5
# => 10
```

When stdin is not a terminal, each line is evaluated and only the results are printed.

## Options

| Option | Description |
|---|---|
| `-c`, `--copy` | Copy result to clipboard |
| `-p N`, `--precision N` | Set decimal precision |
| `-n`, `--no-cache` | Disable cache |
| `-v`, `--verbose` | Verbose output |
| `-l LOCALE`, `--locale LOCALE` | Set locale |
| `-h`, `--help` | Show help |
| `-V`, `--version` | Show version |

## Interactive commands

| Command | Description |
|---|---|
| `ans` | Reference the previous successful result (matched as a whole word) |
| `copy` / `cp` | Copy last result to clipboard |
| `exit` / `quit` | Exit interactive mode |
| `Ctrl+D` | Exit interactive mode |

## License

MIT
