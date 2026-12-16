# tuvor examples

Worked examples for tuvor: each one shows a small input with a case clash problem and the exact report it produces.

## Example 1

```
$ tuvor sample1.txt
tuvor: path 1: fix (case clash)
```

Exit status: 1.

## Example 2

```
$ tuvor sample2.txt
tuvor: path 2: ok (case clash)
```

Exit status: 0.

## Example 3

```
$ tuvor sample3.txt
tuvor: path 3: warn (case clash)
```

Exit status: 1.

