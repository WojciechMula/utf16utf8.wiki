Welcome to the utf16utf8 wiki!
the number of leading bytes in an 8-byte word.
```
        uint use = __builtin_ctzll(((b8 ^ 0x6060606060606060LL)
                                                        - 0xC0C0C0C0C0C0C0C0LL)
                                                    & 0xE0E0E0E0E0E0E0E0LL) / 8;
```