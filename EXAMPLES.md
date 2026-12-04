# cazuh examples

Worked examples for cazuh: each one shows a small input with a utf16 escape problem and the exact report it produces.

## Example 1

```
$ cazuh sample1.txt
cazuh: document 1: ok (utf16 escape)
```

Exit status: 0.

## Example 2

```
$ cazuh sample2.txt
cazuh: document 2: ok (utf16 escape)
```

Exit status: 0.

## Example 3

```
$ cazuh sample3.txt
cazuh: document 3: fix (utf16 escape)
```

Exit status: 1.

