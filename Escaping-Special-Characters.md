## Problematic characters

- `%`: wrong return value
- `+`: solved
- `/`: network error
- `\`: network error
- `´`: misinterpreted
- `°`: misinterpreted
- `§`: misinterpreted
- Non-ASCII-characters (including ä, ö, and ü): not covered
- All other characters: solved

## ASCII Table – Hex to ASCII Value Character Code Chart

Link: https://www.freecodecamp.org/news/ascii-table-hex-to-ascii-value-character-code-chart-2/

## How to encode special characters in JavaScript

Link: https://stackoverflow.com/questions/75980/when-are-you-supposed-to-use-escape-instead-of-encodeuri-encodeuricomponent

## How to convert a string into a hex representation

Link: https://gist.github.com/valentinkostadinov/5875467

## URLDecoder (`+` and `%`)

**Problem**: Characters that get encoded have % and + signs in them, so although this helps with % and + characters in a string, it also doesn't decode things like %20 (space) because you are taking out the percent before decoding.

**Solution**: A solution is to replace %2B (+) and %25 (%) instead.

Source: https://stackoverflow.com/questions/6067673/urldecoder-illegal-hex-characters-in-escape-pattern-for-input-string