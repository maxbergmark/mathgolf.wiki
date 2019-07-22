
## Zero operand commands

| Command | Function |
|:-:|--:|
| ☻ | 16 |
| ♥ | 32 |
| ♦ | 64 |
| ♣ | 128 |
| ♠ | 256 |
| • | 512 |
| ◘ | 1024 |
| ○ | 2048 |
| ◙ | 4096 |
| ♂ | 10 |
| ♀ | 100 |
| ♪ | 1000 |
| ♫ | 10000 |
| ☼ | 100000 |
| ► | 1000000 |
| ◄ | 10000000 |
| ↕ | 100000000 |
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 8 | 8 |
| 9 | 9 |
| A | 11 |
| B | 12 |
| C | 13 |
| D | 14 |
| E | 15 |
| F | 17 |
| G | 18 |
| H | 19 |
| I | 20 |
| J | 21 |
| K | 22 |
| L | 23 |
| M | 24 |
| N | 25 |
| O | 26 |
| P | 27 |
| Q | 28 |
| R | 29 |
| S | 30 |
| T | 31 |
| U | 33 |
| V | 34 |
| W | 35 |
| X | 36 |
| Y | 37 |
| Z | 38 |
| b | -1 |
| c | -2 |
| d | -3 |
| e | e (2.71828...) |
| ƒ | random float in range [0,1] |
| ª | [1] |
| º | [0] |
| ╟ | 60 |
| ╚ | 3600 |
| ╔ | 86400 |
| ▄ | lowercase alphabet as string |
| π | pi (3.14159...) |
| τ | tau (2*pi) |
| φ | golden ratio (1.618...) |

## Single operand commands

| Command | Description | Integer | Float | String | List  |
|:-:|:-:|:-:|:-:|:-:|:-:|
| ¶ |   | is_prime(a) | - | a.split() | i.m. |
| ! |   | gamma(a+1) | gamma(a+1) | a.lower() | i.m. |
| $ |   | chr(a) | - | ord(a) | i.m. |
| ( |   | a-1 | a-1 | chr(ord(a)-1) | i.m. |
| ) |   | a+1 | a+1 | chr(ord(a)+1) | i.m. |
| f |   | fibonacci(a) | - | - | i.m. |
| h |   | a, len(str(a)) | - | a, len(a) | a, len(a) |
| i |   | a | int(a) | int(a) | i.m. |
| n |   | a, "\n" | a, "\n" | a, "\n" | "\n".join(a) |
| r |   | list(range(0, a)) | list(range(0, int(a))) | - | i.m. |
| s |   | - | - | ''.join(sorted(a)) | sorted(a)
| w |   | random.randint(0, a) | - | random.choice(a) | random.choice(a) |
| x |   | int(str(a)[::-1]) | - | a[::-1] | a[::-1] |
| y |   | - | - | - | int(''.join([str(n) for n in a])) or ''.join([str(n) for n in a]) |
| z |   | - | - | ''.join(sorted(a))[::-1] | sorted(a)[::-1] |
| ~ |   | -a-1 | - | evaluate(a) | i.m. for lists of ints |
| ü |   | math.ceil(a) | math.ceil(a) | - | i.m. |
| â |   | to_base(a, 2) -> list | - | - | - |
| ä |   | - | - | - | from_base(a, 2) -> int |
| à |   | to_base_string(a, 2) -> string | - | - | - |
| å |   | - | - | from_base_string(a, 2) -> int | i.m. |
| ¢ |   | "%X" % a | - | int(a, 16) | i.m. |
| £ |   | len(str(a)) | - | len(a) | len(a) |
| ¥ |   | a % 2 | a % 2 | - | i.m. |
| ó |   | 2**a | 2**a | - | i.m. |
| ú |   | 10**a | 10**a | - | i.m. |
| ñ |   | palindromize(a) | - | palindromize(a) | palindromize(a) |
| Ñ | check if palindrome | int(str(a) == str(a)[::-1]) | - | int(a == a[::-1]) | int(a == a[::-1]) |
| ½ | halve | a//2 | a/2 | a[::2], a[1::2] | i.m. |
| ¼ | quarter | a//4 | a/4 | a[:len(a)//2] | a[:len(a)//2] |
| ░ | to string  | str(a) | str(a) | - | i.m. |
| ▒ | split or duplicate | [int(n) for n in str(a)] | - | list(a) | 2*a |
| ▓ | average | - | - | - | sum(a)/float(len(a))
| │ | differences | digit_differences(a) -> list | - | - | differences(a) |
| ┤ | pop from right | - | - | a[:-1], a[-1] | a[:-1], a[-1] |
| ╡ | discard from right | - | - | a[:-1], a[-1] | a[:-1], a[-1] |
| ┐ | push TOS-1 without popping | a, a-1 | a, a-1 | a, decrement(a) | i.m. | 
| └ | push TOS+1 without popping | a, a+1 | a, a+1 | a, increment(a) | i.m. | 
| ┴ | check if equal to 1 | a == 1 | a == 1 | - | - |
| ┬ | check if equal to 0 | a == 0 | a == 0 | - | - |
| ├ | pop from leftt | - | - | a[1:], a[0] | a[1:], a[0] |
| ─ | flatten array | divisors(a) | - | - | flatten(a) |
| ╞ | discard from left | - | - | a[1:] | a[1:] |
| ╦ | fetch single dictionary word | dictionary[a] | - | - | i.m. |
| ╨ | closest power of two above | 2**int(math.log(a, 2)+1) | 2**int(math.log(a, 2)+1) | - | i.m. |
| ╤ | symmetric range | range(-a, a+1) | range(-int(a), int(a)+1) | - | - |
| ╥ | closest power of two below | 2**int(math.log(a, 2)) | 2**int(math.log(a, 2)) | - | i.m. |
| ╒ | 1-based range | list(range(1,a+1)) | list(range(1, int(a)+1)) | - | i.m. | 
| ╫ | left-rotate | int(bin(a)[3:]+'1', 2) | - | a[1:] + a[0] | a[1:] + a[0] |
| ╪ | right-rotate | int(str(a&1)+bin(a)[2:-1], 2) | - | [a[-1]] + a[:-1] | [a[-1]] + a[:-1] |
| ┘ | convert to boolean | int(is_truthy(a)) | int(is_truthy(a)) | int(is_truthy(a)) | i.m. |
| ┌ | convert to inverted boolean | int(is_falsey(a)) | int(is_falsey(a)) | int(is_falsey(a)) | i.m. |
| ▀ | unique elements | - | - | unique(a) -> str | unique(a) -> list | 
| Σ | sum | digit_sum(a) | - | - | sum(a) | *
| σ | remove leading zeroes / sign | sign(a) | sign(a) | a.lstrip("0") | i.m. |
| δ | capitalize string | - | - | a.capitalize() | i.m. |
| ∞ | double | a*2 | a*2 | a*2 | i.m. |
| ∩ | multiplicative inverse | 1/a | 1/a | - | i.m. |
| ± | absolute value | abs(a) | abs(a) | - | i.m. |
| ⌠ | increment twice | a+2 | a+2 | chr(ord(a)+2) | i.m. |
| ⌡ | decrement twice | a-2 | a-2 | chr(ord(a)-2) | i.m. |
| ° | is perfect square | is_square(a) | is_square(a) | - | - |
| √ | square root or split | sqrt(a) | sqrt(a) | a.split("\n") | i.m. |
| ⁿ | cube | a**3 | a**3 | - | i.m. |
| ² | square | a**2 | a**2 | - | i.m. |
| ■ | cartesian self-product, next collatz | collatz(a) | - | - | product(a, a)