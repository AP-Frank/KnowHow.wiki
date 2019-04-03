# Limit the line length which is displayed by grep

````bash
# Regex, max 10 symbols before and 10 symbols after
grep -r -E -o ".{0,10}mirror_meta.{0,10}" .
````