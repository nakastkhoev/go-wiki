# Go Wiki

A small Wiki application built with Go.

The project allows users to create, view, edit, and save Wiki pages. It also supports linking pages together using special link syntax.

## Features

- Create new Wiki pages.
- View existing pages.
- Edit and save pages.
- Store page content in separate `.txt` files.
- Cross-page links using `[PageName]` syntax.
- Automatically convert Wiki links into HTML links.
- FrontPage as the homepage.
- HTML templates using `html/template`.
- HTML template caching.
- URL validation using regular expressions.
- Page styling with CSS.

## Technologies

- Go
- net/http
- html/template
- regexp
- os
- HTML5
- CSS3

## Project Structure

```text
gowiki/
├── wiki.go
├── README.md
│
├── tmpl/
│   ├── edit.html
│   └── view.html
│
└── data/
    ├── FrontPage.txt
    └── golang.txt
```

## Getting Started

Go must be installed on your machine.

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project directory:

```bash
cd go-wiki
```

3. Run the application:

```bash
go run wiki.go
```

4. Open your browser:

```text
http://localhost:8080/
```

## Working with Wiki Pages

To create a new page, navigate to:

```text
http://localhost:8080/view/PageName
```

If the page does not exist, the application will prompt you to create it.

To create links between pages, use square brackets:

The application automatically converts `[Wiki]` into a link to the corresponding page.
