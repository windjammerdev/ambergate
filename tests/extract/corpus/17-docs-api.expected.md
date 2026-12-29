# Parser API

The parser turns bytes into a tree.

## parse_document

`parse_document(source)` returns the [DOM](https://corpus.example/dom) and its root.

```
let parsed = parse_document("<p>hi</p>")
let root = parsed.root
```

### Errors

The parser never fails. It reports *parse errors* and goes on.
