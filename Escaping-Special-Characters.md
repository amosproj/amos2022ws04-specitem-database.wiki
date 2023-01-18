# Special characters

The previous implementation crashed when we use special characters like `/` in the search field. In order to prevent our app from crashing, a 2-step encoding mechanism has been developed. Firstly, the search pattern entered by the user will be converted using percent encoding into the hex code representation. During the second step, the hex code string will be encoded using `encodeURIComponent()`.

The conversion from the original string into a hex representation is required as all characters will be affected. The `encodeURIComponent()` function, which is used for URL encoding, only considers a certain set of special characters (not all special characters are covered) which causes troubles using `/` and `\` resulting in an error code `400 Bad Request`, even if we use the `no-cors` policy for the `GET` request, it will result in a `400 Bad Request` error as the hex representation after the percent encoding of the URL (e.g. `%2f%`) is automatically interpreted and transformed back to the raw string (e.g. `/`). As you can see, as the `/` appears again after the automatic transformation. Furthermore, `+` and `%` won't be recognized as `encodeURIComponent()` uses the percent encoding. For example, if we look for `%68%69`, the resulting search pattern is `hi`. In this case, `%68%69` is interpreted as 2 characters encoded (i.e. `hi`) in percent encoding using a hex representation, **although we were looking for the search pattern `%68%69`**. 

The decoding mechanism happens in the reverse order.
**Note**: An extra step is made before using `URLDecoder.decode()` (cf. section _URLDecoder_).

Here is an example with the search pattern `!"§$%&/(`.

<img width="424" alt="image" src="https://user-images.githubusercontent.com/58821481/212561891-26ee1905-d741-48b5-9c17-c5448541db5c.png">

<img width="1289" alt="image" src="https://user-images.githubusercontent.com/58821481/212562305-731c9759-19fb-4ed3-8788-66ab28356540.png">

## Solved

The following characters are handled properly:

- `+`
- `/`
- `\`
- `%`
- ASCII characters

## Problematic characters

The following characters are not recognized properly:

- Non-ASCII-characters (including ä, ö, and ü): not covered

**Note**: Char set which has been used is UTF-8.

# Supplements

## ASCII Table – Hex to ASCII Value Character Code Chart

Link: https://www.freecodecamp.org/news/ascii-table-hex-to-ascii-value-character-code-chart-2/

## How to encode special characters in JavaScript

- https://stackoverflow.com/questions/75980/when-are-you-supposed-to-use-escape-instead-of-encodeuri-encodeuricomponent
- https://stackoverflow.com/questions/332872/encode-url-in-javascript
- https://stackoverflow.com/questions/2992231/slashes-in-url-variables
- https://tutorial.eyehunts.com/js/javascript-escape-backslash-example-code/

## How to convert a string into a hex representation

Link: https://gist.github.com/valentinkostadinov/5875467

## URLDecoder (`+` and `%`)

**Problem**: Characters that get encoded have % and + signs in them, so although this helps with % and + characters in a string, it also doesn't decode things like %20 (space) because you are taking out the percent before decoding.

**Solution**: A solution is to replace %2B (+) and %25 (%) instead.

- https://stackoverflow.com/questions/6067673/urldecoder-illegal-hex-characters-in-escape-pattern-for-input-string

## Escaping `#` in SQL

- https://stackoverflow.com/questions/64910627/how-do-i-search-percentage-sign-in-text-using-ilike-operator-in-postgresql

## application/x-www-form-urlencoded

- https://url.spec.whatwg.org/#application/x-www-form-urlencoded

## URLDecoder

- https://docs.oracle.com/javase/8/docs/api/java/net/URLDecoder.html