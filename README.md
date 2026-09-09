# MindMap Generator

A web-based mind mapping platform built as a Sem-5 project — create, organize, and visualize ideas with an interactive mindmap editor, ready-made templates, and AI-assisted mindmap generation from uploaded documents.

**Live demo:** [mindmap.xo.je](http://mindmap.xo.je)

## Features

- 🔐 **User accounts** — signup, login, and profile management with hashed passwords
- 🧠 **Interactive mindmap editor** — pan/zoom canvas for building and editing node-based mindmaps
- 📋 **Templates** — start from pre-built structures like SWOT Analysis and Project Plan
- 🤖 **Automated mindmap generation** — upload a document (PDF/TXT/image) and automatically generate a mindmap from its content using keyword extraction
- 📊 **Dashboard** — view, search, and manage all your saved mindmaps in one place

## Tech Stack

- **Backend:** PHP (PDO for MySQL)
- **Database:** MySQL
- **Frontend:** HTML5, CSS3, vanilla JavaScript
- **PDF Parsing:** [smalot/pdfparser](https://github.com/smalot/pdfparser) via Composer
- **Image OCR:** [OCR.space](https://ocr.space/) hosted API
- **Mindmap Generation:** Pattern-based keyword extraction (stop-word filtering + word-frequency analysis) — chosen over a local LLM (an earlier Ollama + Phi prototype, see `test.php`) because free shared hosting doesn't have the RAM/CPU to run a local model reliably

## Getting Started (Local Setup)

### Prerequisites
- PHP 7.4+ with PDO MySQL extension
- MySQL / MariaDB
- [Composer](https://getcomposer.org/)
- [XAMPP](https://www.apachefriends.org/) (or similar local server stack)

### Installation

1. Clone the repository into your local server's document root:
   ```bash
   git clone https://github.com/Pratik-Ro-y/MINDMAP_new.git
   ```

2. Install PHP dependencies:
   ```bash
   composer install
   ```

3. Create the database and import the schema:
   ```sql
   CREATE DATABASE mindmap_generator;
   ```
   Then import `dataabase_setup.sql` into it via phpMyAdmin or the MySQL CLI.

4. Configure your database connection and OCR API key in `config.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'mindmap_generator');
   define('OCR_SPACE_API_KEY', 'your-ocr-space-key'); // free key from https://ocr.space/ocrapi
   define('BASE_URL', 'http://localhost/MINDMAP_new/');
   ```
   ⚠️ `config.php` holds real credentials — keep it out of version control (add it to `.gitignore`) and never commit real values. Use the placeholders above only as a local template.

5. Visit the project in your browser and sign up for an account to get started.

## Deployment Notes

This project is deployed on free shared hosting (InfinityFree). A few things to keep in mind if deploying elsewhere:

- Update `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`, and `BASE_URL` in `config.php` to match your hosting provider's credentials.
- The `vendor/` folder must be uploaded in full (zip and extract server-side if your host's file manager struggles with many small files).
- Image uploads are OCR'd via the OCR.space hosted API (not a local Tesseract binary), so this works on free shared hosting too — it just needs a valid `OCR_SPACE_API_KEY` in `config.php`. Text files, PDFs, and images all work in both local and shared-hosting environments.
- Password-protected/secured PDFs are not supported by the parsing library and will return a clear error message.
- ⚠️ **`config.php` in this repo currently contains real, live database and OCR API credentials committed to version control.** These should be rotated and moved out of source control (e.g. into a `.gitignore`'d local config or environment variables) — do not reuse them.

## Project Structure

```
├── api/
│   ├── ai_generator.php     # Handles file upload + mindmap generation
│   ├── delete_mindmap.php
│   └── save_mindmap.php
├── config.php                # DB connection + helper functions
├── index.php                 # Landing page
├── login.php / signup.php    # Authentication
├── dashboard.php              # User's mindmap list
├── editor.php                 # Mindmap canvas editor
├── templates.php              # Browse pre-built templates
├── profile.php                 # Account settings
└── dataabase_setup.sql        # Database schema + seed data
```

## Author

Pratik Roy — B.Sc. Computer Science, Modern College of Arts, Science and Commerce, Pune

## License

This project is for academic purposes as part of a Sem-5 coursework submission.
