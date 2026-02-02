# 🚀 Tiny Prompters Stack

Open-source publishing automation tools. Take your book from markdown to KDP (Kindle Direct Publishing) automatically.

## 📦 What's Included

| Tool | Purpose | Status |
|------|---------|--------|
| `book-builder` | Markdown → PDF/EPUB/MOBI | 🚧 In Progress |
| `kdp-uploader` | Automated KDP submissions | 📋 Planned |
| `cover-gen` | AI-powered cover generation | 📋 Planned |
| `audio-script` | Generate audiobook scripts from manuscripts | 📋 Planned |
| `sales-tracker` | KDP/ACX sales aggregation | 📋 Planned |

## 🎯 Quick Start

```bash
# Clone the stack
git clone https://github.com/tinyprompters-maker/tiny-prompters-stack.git
cd tiny-prompters-stack

# Install dependencies
./scripts/install.sh

# Build your first book
./book-builder/build.sh --input ./my-book/ --output ./dist/
```

## 📚 Documentation

- [Getting Started](./docs/getting-started.md)
- [Book Format Specification](./docs/book-format.md)
- [KDP Automation Guide](./docs/kdp-automation.md)
- [API Reference](./docs/api.md)

## 🏗️ Architecture

```
manuscript/
├── book.yml          # Metadata, ISBN, pricing
├── manuscript/       # Chapter markdown files
├── assets/          # Images, illustrations
└── build/
    ├── paperback.pdf
    ├── ebook.epub
    ├── kindle.mobi
    └── audiobook-script.txt
```

## 🛠️ Tech Stack

- **Build Engine:** Pandoc + LaTeX
- **PDF Generation:** Playwright (for complex layouts)
- **Image Processing:** Sharp + ImageMagick
- **Automation:** GitHub Actions + Puppeteer
- **Storage:** S3-compatible (Cloudflare R2)

## 🤝 Contributing

This is a living project. PRs welcome!

- [Issues](../../issues)
- [Discussions](../../discussions)

## 📄 License

MIT - Use it, fork it, build your empire.

---

**Built by:** [Tiny Prompters](https://tinyprompters.com)  
**Part of:** The #Moonshots publishing toolkit
