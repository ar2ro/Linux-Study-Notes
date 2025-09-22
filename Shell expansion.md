
The shell processes a command line through multiple expansions before running it:
- Brace expansion `{}`: Can generate multiple strings of characters
- Tilde expansion `~`: Expand to a path to a user home directory
- Variable expansion `${}`: Replaces text with the value that is stored in a shell variable
- Command substitution `$()`: Replaces text with the output of a command
- Pathname expansion: Historically called globbing, helps to select one or more files by pattern matching

Pathname expansion expands a pattern of special characters that represent wild cards or classes of characters into a list of file names that match the pattern. Before the shell runs your command, it replaces the pattern with the list of file names that matched. If the pattern does not match anything, then the shell tries to use the pattern as a literal argument for the command that it runs.

| Pattern       | Matches                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------- |
| `*`           | Any string of zero or more characters                                                                         |
| `?`           | Any single character                                                                                          |
| `[abc…]`      | Any one character in the enclosed class (between the square brackets)                                         |
| `[!abc…]`     | Any one character not in the enclosed class                                                                   |
| `[^abc…]`     | Any one character not in the enclosed class                                                                   |
| `[[:alpha:]]` | Any alphabetic character                                                                                      |
| `[[:lower:]]` | Any lowercase character                                                                                       |
| `[[:upper:]]` | Any uppercase character                                                                                       |
| `[[:alnum:]]` | Any alphabetic character or digit                                                                             |
| `[[:punct:]]` | Any printable character that is not a space or alphanumeric                                                   |
| `[[:digit:]]` | Any single digit from 0 to 9                                                                                  |
| `[[:space:]]` | Any single white space character, which might include tabs, newlines, carriage returns, form feeds, or spaces |
