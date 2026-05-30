# Quarkdown Templates

[日本語](./README.ja.md) | English

[Quarkdown](https://github.com/iamgio/quarkdown) document templates for Ryukoku University students.

## Templates

### Graduation Thesis (`grad_template.qd`)

A thesis template for the Department of Mathematical Sciences and Informatics,
Faculty of Advanced Science and Technology, Ryukoku University.

- A4 size, 1.5 cm margins, Japanese support
- Auto-numbered sections (Chapter 1, Section 2.1, etc.)
- Auto-numbered tables, figures, equations, and citations
- Title page support

```bash
# Compile
quarkdown c grad_template.qd

# Compile with live preview
quarkdown c grad_template.qd -p -w
```

## Requirements

- [Quarkdown](https://github.com/iamgio/quarkdown)

## File Structure

```
.
├── grad_template.qd    # Thesis template
├── references.bib      # Bibliography
└── image/              # Image directory
```

## License

MIT
