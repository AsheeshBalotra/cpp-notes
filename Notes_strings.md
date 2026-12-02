# String Notes (DSA interviews)

**Abbreviations**
- **ASCII:** American Standard Code for Information Interchange
- **SSO:** small string optimisation

## 1. Inside `std::string`

Inside, a `string` works the same way as a `vector`: it tracks a size and a capacity, keeps its characters in one **contiguous** block, and moves them to a bigger block when that one is full. For the shared parts, see section 1 of `Notes_vectors.md`.

It is its own class, not a `vector` underneath, and it adds two things:
- **Null terminator (`'\0'`):** a zero byte kept after the last character. `size()` does not count it.
- **SSO:** a short string keeps its characters inside the string object, so nothing is allocated on the heap.

`c_str()` returns a pointer to the characters, ending in `'\0'`, for functions that expect C text.

### 1.1 How characters are stored

The same object is used in one of two ways:
```
short:   s [ e t h 0 \0 . . . unused . . . | size ]          (no heap)

long:    s [ pointer | size | capacity ]
              |
              +--> heap: [ e t h e r n e t ... \0 ]
```

Typical sizes (the standard does not require SSO):

| Library       | `sizeof(string)` | Longest string kept inside |
|---------------|------------------|----------------------------|
| Clang (macOS) | 24               | 22 characters              |
| GCC (Linux)   | 32               | 15 characters              |

- The characters are never split between the object and the heap.
- "Inside the object" means wherever the object is: the stack for a local, data or BSS for a global, the heap for a string stored in a `vector`.
- `string s = "eth0";` copies the literal's characters into `s`. The literal stays in the read-only text area, so changing `s[0]` is fine.

The 24 bytes of `string s = "eth0";` with Clang on macOS, in hex (GCC arranges its bytes differently):
```
byte:     0    1    2    3    4     5 to 22     23
value:    65   74   68   30   00    unused      04
meaning:  e    t    h    0    \0                size
```

### 1.2 How it grows

When the text no longer fits inside, the characters are copied to a heap block. The object stays where it is, and its bytes now hold the pointer, size and capacity.

Crossing the limit, with Clang on macOS:
```cpp
string s(22, 'a');       // capacity() 22: characters inside s
s += 'b';                // capacity() 47: characters on the heap
s.resize(4);             // capacity() 47: still on the heap
s.shrink_to_fit();       // capacity() 22: back inside s
```

- Further growth here: capacity 47, 95, 191, 383, roughly doubling each time.
- A string that gets shorter usually keeps its heap block. `shrink_to_fit` is only a request.
- The heap block is freed when the string is destroyed.
- As with a vector, `reserve(n)` makes room up front.

### 1.3 What breaks when it grows

Pointers, references and iterators into the characters become invalid when the characters move.

> [!WARNING]
> Do not keep the pointer from `c_str()` or `data()`. Changing the string can leave it pointing at old or reused bytes.

A short string that moves to the heap:
```cpp
string name = "eth0";
const char* p = name.c_str();                    // points inside the object
name += " is connected to the uplink port";      // moves to the heap
cout << p;                                       // undefined behaviour
```

- With Clang on macOS this printed garbage, and AddressSanitizer reported nothing: `p` still points into `name`, whose bytes now hold other data.
- When a string already on the heap moves to a bigger block, the old block is freed, and AddressSanitizer reports `heap-use-after-free`.

**Fix:** call `c_str()` at the moment you need it:
```cpp
cout << name.c_str();
```

---

## 2. Characters: ASCII and `char` arithmetic

### ASCII values to remember

ASCII (American Standard Code for Information Interchange) gives each character a number:
```
'0' = 48    '9' = 57
'A' = 65    'Z' = 90
'a' = 97    'z' = 122
```

- Order is digits, then uppercase, then lowercase.
- `'a' - 'A'` is 32.
- ASCII has 128 characters, numbered 0 to 127. So `vector<int> seen(128)` has one slot for every ASCII character, indexed by the character itself: `seen[s[i]]`.

### Why 32 works

Uppercase and lowercase letters differ only in one bit, the value 32. That is why `| 32`, `& ~32` and `^ 32` all work.
```
'A' = 65 = 0100 0001
'a' = 97 = 0110 0001
             ^ bit 5 (value 32) is the only difference

'A' | 32    -> 'a'    (set bit 5: to lowercase)
'a' | 32    -> 'a'    (already set, no change)
'a' & ~32   -> 'A'    (clear bit 5: to uppercase)
'A' & ~32   -> 'A'    (already clear, no change)
'A' ^ 32    -> 'a'    (flip bit 5: toggles the case)
'a' ^ 32    -> 'A'
```

- For what `|`, `&`, `^` and `~` do, see section 1 of `Notes_bits.md`.
- The result is an `int`, so cast it: `(char)(c | 32)`.
- Use these only on letters. A digit or symbol can turn into something else.

### `char` arithmetic gives `int`

Results and their types:
```
1 + 'a'           -> 98    (int)
'a' + 'b'         -> 195   (int)
'a'               -> a     (no arithmetic, stays char)
'a' + 1           -> 98
(char)('a' + 1)   -> b
'd' - 'a'         -> 3
'7' - '0'         -> 7
```

- `char`, `short` and `bool` are promoted to `int` before any arithmetic.
- Small types are widened to `int` because `int` is the size the CPU computes with.
- "Smaller than `int`" means fewer bytes. Mixed types convert up: `int + double` is `double`.
- `c += 1` and `c++` keep a `char` a `char`. `c + 1` is an `int`.

| Type        | Size    | Range              |
|-------------|---------|--------------------|
| `bool`      | 1 byte  | 0 or 1             |
| `char`      | 1 byte  | -128 to 127        |
| `short`     | 2 bytes | -32,768 to 32,767  |
| `int`       | 4 bytes | about ±2.1 billion |
| `long long` | 8 bytes | about ±9.2 × 10¹⁸  |

### Counting upper and lower case letters in one array

`'A'` to `'Z'` is 65 to 90 and `'a'` to `'z'` is 97 to 122, so one array indexed by `c - 'A'` covers both cases. The 6 symbols between them (`[ \ ] ^ _` and a backtick) take indexes 26 to 31, which stay unused.

Index of each end of the range:
```
char   ASCII   c - 'A'
'A'    65      0
'Z'    90      25
'['    91      26     junk starts: [ \ ] ^ _ `
'`'    96      31     junk ends
'a'    97      32
'z'    122     57
```

So `need[58]` is enough, with indexes 0 to 57 and 26 to 31 never used:
```cpp
vector<int> count(58, 0);              // index = c - 'A'
for (char c : t) count[c - 'A']++;     // "aAbB": count[0], count[1], count[32], count[33] are each 1
```

Three sizes, all O(1) space:
```
count[128]   index = c                           no arithmetic, 512 bytes
count[58]    index = c - 'A'                     6 unused slots, 232 bytes
count[52]    index = c >= 'a' ? c - 'a' + 26 : c - 'A'     no unused slots, but a branch on every access
```

- Use 128 by default. Use 58 when asked to shrink it: one subtraction and no branch. Lowercase only: `count[26]` with `c - 'a'`.
- **Trap:** `c - 'A'` is only valid for letters. A digit or a space gives a negative index (`'0' - 'A'` is -17, `' ' - 'A'` is -33), which is undefined behaviour. Use 128 when the input can hold other characters.
- Used in 76 Minimum Window Substring (the counts of `t` and of the window).

---

## 3. `stoi` (string to int)

Header `<string>`. Range is -2147483648 to 2147483647. For bigger values use `stoll`.

What `stoi` returns for each input:
```
stoi("42")           -> 42
stoi("-42")          -> -42
stoi("+42")          -> 42
stoi("007")          -> 7
stoi("-007")         -> -7
stoi("-0")           -> 0
stoi("   -42")       -> -42
stoi("42   ")        -> 42
stoi("42abc")        -> 42
stoi("3.99")         -> 3
stoi("4 2")          -> 4
stoi("abc")          -> throws invalid_argument
stoi("--5")          -> throws invalid_argument
stoi("")             -> throws invalid_argument
stoi("2147483648")   -> throws out_of_range
```

- It needs a digit at the start (after optional spaces and one `+` or `-`).
- It stops quietly at the first non-digit.

---

## 4. `to_string` (number to string)

Header `<string>`. The reverse of `stoi`.
- A `double` always gets 6 decimal places.
- A negative number keeps its `-`, so `to_string(-56).size()` is 3.

What `to_string` returns:
```
to_string(1234)                       -> "1234"
to_string(-56)                        -> "-56"
to_string(3.14)                       -> "3.140000"
to_string(12) + "," + to_string(34)   -> "12,34"
to_string(1234).size()                -> 4
```

Adding up the digits of a number:
```cpp
for (char ch : to_string(1234)) sum += ch - '0';   // sum = 10
```

---

## 5. `substr` (substring)

`s.substr(pos, len)` returns a copy. **`len` is a length, not an end index.**
```
s = "Hello, World!"

s.substr(7, 5)          -> "World"
s.substr(7, 1)          -> "W"      (the count starts at s[7] itself)
s.substr(7)             -> "World!"
s.substr(0, 5)          -> "Hello"
s.substr(s.size() - 3)  -> "ld!"
s.substr(7, 100)        -> "World!"
s.substr(s.size())      -> ""
s.substr(s.size() + 1)  -> throws out_of_range
s.substr(i, j - i + 1)  -> index i to j inclusive (i = 7, j = 11 gives "World")
```

> [!WARNING]
> `len` counts `s[i]` itself: `s.substr(i, len)` is `s[i .. i+len-1]`. So `s.substr(i, 2)` is `s[i]` and `s[i+1]`, two characters, not `s[i]` plus two more. The end `i + len` is one past the last character taken, so a piece fits when `i + len <= s.size()`, with `<=`, not `<`. I got this wrong in 139.

Split at a delimiter: find where the separator is, then cut before it and after it.
```
p = "name=Ada",  eq = p.find('=')
p.substr(0, eq)         -> "name"
p.substr(eq + 1)        -> "Ada"
```

When the delimiter is missing, `find` returns `string::npos`, and both halves come out as the whole string:
```
p = "nameAda",  eq = p.find('=')   -> string::npos
p.substr(0, eq)                    -> "nameAda"    (a length past the end means "to the end")
p.substr(eq + 1)                   -> "nameAda"    (npos + 1 wraps round to 0)
```

- **Trap:** no error tells you the split failed. Check `if (eq == string::npos)` before you cut.

---

## 6. `find` / `rfind` (search)

`s.find(x, pos)` finds the first match, and `s.rfind(x, pos)` finds the last. `x` is a string or a `char`. `pos` is optional: where to start (for `rfind`, the latest index a match may start at).
They return the index of the match, or `string::npos` if there is none.
```
s = "the cat sat on the mat"

s.find("cat")        -> 4
s.find('s')          -> 8
s.find("the", 1)     -> 15
s.rfind("the")       -> 15
s.rfind("the", 14)   -> 0
s.find("dog")        -> npos
```

Checking for a match, and looping over every match:
```cpp
if (s.find("cat") != string::npos) { /* contains */ }

for (size_t p = s.find("at"); p != string::npos; p = s.find("at", p + 1))
    cout << p << " ";            // 5 9 20
```

- `npos` is the largest `size_t` value, so compare against it.
- **Trap:** `if (s.find("cat"))` is wrong. It is false when the text is found at index 0 and true when it is not found.

---

## 7. `erase` (remove characters)

It changes `s` itself.
- `erase(pos, len)`: removes `len` characters from `pos`. `len` is a length, not an end index, and is optional (the default is to the end).
- `erase(it)`: removes one character.
- `erase(first, last)`: removes `[first, last)`.

The first form returns `s`. The iterator forms return an iterator to the next character.

What each call leaves in `s`:
```
s = "Hello World"                       (each line starts again from this s)

s.erase(5, 1)                       -> "HelloWorld"
s.erase(5)                          -> "Hello"
s.erase(5, 100)                     -> "Hello"
s.erase(s.size() - 1)               -> "Hello Worl"
s.erase(s.begin() + 5)              -> "HelloWorld"
s.erase(s.begin(), s.begin() + 6)   -> "World"
s.erase()                           -> ""
s.erase(s.size() + 1)               -> throws out_of_range
```

One `erase` shifts every character after the removed part to the left, so it costs O(n). Erasing at the very end is cheap, because nothing follows.

Calling `erase` inside a loop shifts the rest of the string every time, which makes the loop O(n²). Removing every space:
```cpp
// O(n²): each erase shifts everything after i
for (int i = 0; i < (int)s.size(); )
    if (s[i] == ' ') s.erase(i, 1); else i++;

// O(n): remove moves the kept characters forward once, then erase cuts off the tail
s.erase(remove(s.begin(), s.end(), ' '), s.end());   // remove is in <algorithm>

// O(n), C++20: the same thing in one call
erase(s, ' ');
```
```
s = "a b c d"   -> "abcd"   (all three versions)
```

- Measured on a 200,000-character string, half spaces: the loop took 160 ms, and `remove` + `erase` took 45 µs.
- Building a new string with `+=` for each character you keep is also O(n).

---

## 8. Case helpers: `tolower` / `toupper`, `isupper` / `islower`

All four work on one character (header `<cctype>`) and return an `int`.
```
(char)tolower('Q')   -> 'q'
(char)toupper('q')   -> 'Q'
isupper('A')         -> non-zero (true)
islower('A')         -> 0 (false)
```

- **Trap:** `isupper(c) == true` is wrong. The `is...` functions return non-zero for true, not always 1, and `true` converts to 1, so the comparison can fail. Write `if (isupper(c))`.

Whole string (C++ has no built-in):
```cpp
string toLower(string s) {
    transform(s.begin(), s.end(), s.begin(), [](unsigned char c) { return (char)tolower(c); });
    return s;
}
// toUpper: the same with toupper
```
```
toLower("Hello World")   -> "hello world"
toUpper("Hello World")   -> "HELLO WORLD"
```

- Cast the result to `char`: `cout << tolower('Q')` prints `113`, not `q`.

---

## 9. Number bases (base 2, 7, 16, 64)

**What a base means:** base `b` uses the digits `0` to `b - 1`, and each position is worth `b` times the one to its right.
```
base 10:  345      = 3×100 + 4×10 + 5×1
base 7:   202      = 2×49  + 0×7  + 2×1          = 100
base 2:   1100100  = 64 + 32 + 4                  = 100
base 16:  64       = 6×16  + 4×1                  = 100
```

100 (base 10), 202 (base 7), 1100100 (base 2) and 64 (base 16) are the same number written in different systems.

**Number to base `b`:** take `n % b` as the next digit (from the right), set `n = n / b`, repeat until `n` is 0, then reverse.
```
100 to base 7:
100 / 7 = 14   remainder 2    <- last digit
 14 / 7 =  2   remainder 0
  2 / 7 =  0   remainder 2    <- first digit
read upward: "202"
```

Any base from 2 to 36:
```cpp
string toBase(int n, int base) {                 // base 2 to 36
    if (n == 0) return "0";
    const string digits = "0123456789abcdefghijklmnopqrstuvwxyz";
    long long x = n;                             // long long so -INT_MIN does not overflow
    bool negative = x < 0;
    if (negative) x = -x;
    string s;
    while (x > 0) {
        s.push_back(digits[x % base]);           // remainder picks the digit symbol
        x /= base;
    }
    if (negative) s.push_back('-');
    reverse(s.begin(), s.end());
    return s;
}
```
```
toBase(100, 7)    -> "202"
toBase(100, 2)    -> "1100100"
toBase(100, 16)   -> "64"
toBase(255, 16)   -> "ff"
toBase(-7, 7)     -> "-10"
toBase(0, 7)      -> "0"
```

**Base `b` string to number:** read left to right, `n = n * b + digit`.
```cpp
int fromBase(const string& s, int base) {
    int n = 0;
    for (char c : s) n = n * base + (c - '0');   // digits 0-9 only
    return n;
}
```
```
fromBase("202", 7)         -> 100
fromBase("1100100", 2)     -> 100
stoi("202", nullptr, 7)    -> 100     (stoi does this for bases 2 to 36)
stoi("ff", nullptr, 16)    -> 255
```

**Base 64** needs 64 symbols. The standard alphabet is `A-Z` = 0-25, `a-z` = 26-51, `0-9` = 52-61, `+` = 62, `/` = 63.
```
100 / 64 = 1 remainder 36   -> digits 1, 36   -> "Bk"
```

- "Base64 encoding" (emails, URLs, images) is different: it turns raw bytes into text 6 bits at a time, using the same alphabet.

Remember:
- Digits come out last first, so `push_back` then `reverse` once (same as Add Strings).
- `0` needs its own check, or the loop never runs and you return `""`.
- Negatives: convert the absolute value, then add `-`.
- Bases above 10 use letters for digits: in base 16, `a` = 10 and `f` = 15.

**Practice:** 504 Base 7, 67 Add Binary, 405 Convert a Number to Hexadecimal, 168 Excel Sheet Column Title (base 26 with no zero digit, so subtract 1 before each `%`), 171 Excel Sheet Column Number.
