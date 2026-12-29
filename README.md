# BloodNotes

A lightweight command-line notes manager built with the **Blood programming language**. Create, view, search, edit, and delete notes directly from your terminal, with persistent local file storage.

## Features

- **Create notes** with automatically assigned IDs.
- **List notes** stored on your machine.
- **Search notes** by keyword.
- **Edit notes** using their IDs.
- **Delete notes** using their IDs.
- **Persistent storage** in a local `notes.txt` file.
- **Input validation** to protect the simple storage format.

## Requirements

- [Blood](https://github.com/anomalyco/blood) installed.
- Linux, macOS, or a supported Blood development environment.
- Clang 16 or newer on Linux.

> **Note:** Blood is currently pre-alpha and its syntax and APIs may change before version 1.0. This project is an educational experiment, not production software.

## Installation

Install Blood using the official installer:

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Clone this repository:

```bash
git clone https://github.com/krishnagupta-007/BloodNotes-CLI-Notes-Manager.git
cd BloodNotes-CLI-Notes-Manager
```

Check and test the project:

```bash
blood check
blood test
```

## Usage

Run commands from the project directory.

### Add a note

```bash
blood run -- add "Read the Blood language guide"
```

### List all notes

```bash
blood run -- list
```

### Search notes

```bash
blood run -- search "Blood"
```

### Edit a note

Use the note ID shown by the list command:

```bash
blood run -- edit 1 "Complete the Blood language guide"
```

### Delete a note

```bash
blood run -- delete 1
```

### Show help

```bash
blood run -- help
```

## Data storage

BloodNotes stores notes in `notes.txt` in the current working directory. Each record contains a numeric ID and note text. The file is created automatically when the first note is added.

The generated data file is excluded from Git so personal notes are not accidentally committed.

## Project structure

```text
BloodNotes-CLI-Notes-Manager/
├── main.blood
├── package.blood
├── README.md
├── LICENSE
└── .gitignore
```

## Learning objectives

This project is intended to practise:

- Blood syntax and functions.
- Command-line argument handling.
- File-system operations and persistent storage.
- Collections and string processing.
- Basic validation and error handling.
- Writing and running tests.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
