# SignEdit

A simple sign edit function ~~with better CJK support~~

## Command

As admin:

```
/nu se edit [line] [text]|clear
```

Set the aimed sign to `[text]` on line `[line]`.

As player:

Hold a sign item, and use the command to edit it - the sign will display the updated content when placing.

```
/nu se sign [line] [text]
```

## Config

File `config.yml`

```
signedit:
  disabledFormattingCodes:
  - k
  max_length: 15
```

## Permission

* Admin `nu.se.admin`
* Player `nu.se.player`

## Usage

See commands.
