# Contributing

Thanks for helping improve the index. This repository aggregates links; please follow these rules to keep it clean and useful.

Before you start
- Verify your link is publicly accessible
- Prefer stable, canonical repo links (avoid shorteners)
- Ensure the solution has a minimal README and a license

How to add a link
1. Find the correct category and problem title in `README.md`
2. Add a new language-tagged link at the end of the existing line
3. Keep alphabetical order by GitHub username where practical
4. Use the format `[[username (Language)]](https://github.com/user/repo/path)`

Example edit
```
**Fibonacci Sequence** - ... existing links ... [[newuser (Rust)]](https://github.com/newuser/awesome-fib/src/main.rs)
```

Formatting guidelines
- Do not wrap lines unnecessarily; keep one problem per line
- Use consistent language casing: Python, JavaScript, C, C++, Go, Java, Ruby, Rust, Swift, Bash, Haskell
- If adding multiple links for the same author/language, prefer a single, best-quality link

Broken links
- If you notice a dead link, replace it with a working mirror from the same author if available
- Otherwise, remove the dead link and optionally replace it with a similar-quality alternative

Adding documentation for your linked project
- If you maintain a linked solution, add clear usage instructions and (if applicable) public API docs in your repo
- Optionally reference the template at `docs/templates/api_template.md`

License and attribution
- Respect the linked project’s license; do not copy code here
- Attribute authors via their GitHub username in the link label