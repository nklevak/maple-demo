# Maple demo

Public prototype hosted on GitHub Pages (no password).

- `src/maple.html` — the source you edit (git-ignored)
- `index.html` — the published copy of `src/maple.html`
- `v2/index.html` — same page at `/v2/`

## Making changes

1. Edit `src/maple.html` (open it directly in a browser to preview).
2. Copy it to the published files:
   `cp src/maple.html index.html && cp src/maple.html v2/index.html`
3. Commit and push `index.html` and `v2/`.

## Turning the password back on

`encrypt.py` and `gate_template.html` are still here. To protect the site again:
`python3 encrypt.py "your-password"` and
`python3 encrypt.py "your-password" src/maple.html v2/index.html`, then push.
