# Library Management System

A command-line Library Management System in C that stores book records in a plain-text file (`librarydata.txt`) and supports adding, viewing, searching, issuing, and returning books.

## Features

- **Add New Book:** Adds a book with a unique numeric ID, title, author, and default `Available` status (`isIssued = 0`).
- **Display All Books:** Lists all stored books along with their ID, title, author, and current availability.
- **Search Book:** Looks up books by exact **Book ID** or substring match on **Title**.
- **Issue Book:** Marks an available book as issued (`isIssued = 1`) and blocks duplicate issuing.
- **Return Book:** Marks an issued book as available (`isIssued = 0`).
- **File Persistence:** Loads records from `librarydata.txt` at startup and writes updates after changes.
- **Input Handling:** Rejects non-numeric menu/ID input and clears remaining characters from `stdin`.

## File Layout

```text
.
├── main.c            # C source code
├── librarydata.txt   # Auto-generated book database (created on save)
└── README.md
```

## Storage Format

Each record occupies one pipe-delimited line in `librarydata.txt`:

```text
id|isIssued|title|author
```

- `id` — Integer book ID
- `isIssued` — `0` (Available) or `1` (Issued)
- `title` — Book title (up to 99 characters)
- `author` — Author name (up to 99 characters)

## Build & Run

```bash
gcc -Wall -Wextra -o library_management main.c
./library_management
```

## Menu

1. Add New Book
2. Display All Books
3. Search Book (by ID or Title)
4. Issue Book
5. Return Book
6. Exit (saves data and quits)

## Notes & Limits

- Fixed capacity of `100` books (`MAXBOOKS`).
- Title search is case-sensitive.
- Avoid `|` characters or newlines inside titles and author names so `librarydata.txt` parses cleanly.
- If you are publishing the snippet from the prior turn as-is, fix the two signature/pointer typos in `main.c` (`FILE *fp` and `int *count` in `loadFromFile` and `addBook`) before committing a buildable release.

## GitHub Upload Steps

```bash
git init
git add main.c README.md
git commit -m "Initial commit: C library management system"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```
