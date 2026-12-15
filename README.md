# Online BookStore Management System (Java Swing & MySQL)

A desktop bookstore and library management application built in **Java Swing** with a **MySQL (JDBC)** backend as a university Software Engineering / OOP team project at Helwan University.

The app separates **Admin** and **Reader/Customer** workflows, letting admins manage inventory (add, edit, delete, and list books) while users sign up, browse available titles, search the catalog, and manage their cart.

## My Contribution
I built the **Book Lookup & Editing module** across both the Admin and Cart views:
- **Book ID Lookup (`src/edit/idbeforeedit.java`):** Implemented the lookup window where an admin enters a target book ID, validates it against the `libraryproject` MySQL database via JDBC, and passes the selected ID into the editor form.
- **Admin Book Editor (`src/edit/editform.java`):** Built the Swing form and SQL `SELECT`/`UPDATE` queries to load existing book metadata (title, author, description, price, discount, quantity, URLs) and save changes back to MySQL.
- **Cart / Book Details View (`src/cart/editform.java`):** Implemented the reader-side book inspection and cart integration form connected to `Connec` and `UsersManger`.

## Application Screenshots

<p align="center">
  <img src="./08_login.png" alt="BookStore Login Screen" width="48%" />
  <img src="./01_signin.png" alt="BookStore Sign Up Screen" width="48%" />
</p>
<p align="center">
  <img src="./02_admin_dashboard.png" alt="BookStore Admin Dashboard" width="48%" />
  <img src="./03_add_book.png" alt="BookStore Add Book Form" width="48%" />
</p>
<p align="center">
  <img src="./06_edit_id_lookup.png" alt="BookStore Edit Book ID Lookup" width="48%" />
  <img src="./07_delete_book.png" alt="BookStore Delete Book Screen" width="48%" />
</p>
<p align="center">
  <img src="./05_user_window.png" alt="BookStore User Portal" width="48%" />
</p>

## System Flow & Architecture

```mermaid
flowchart LR
    START["Login / SignUp (SignIn package)"] --> AUTH{"Role Check (MySQL JDBC)"}
    AUTH -->|"Admin"| ADMIN["Admin Dashboard (libraryproject.Admin)"]
    AUTH -->|"Reader / User"| USER["User Window (user.userwindow)"]

    ADMIN --> ADD["Add Book (AddBook)"]
    ADMIN --> EDIT["Edit Book by ID (edit.idbeforeedit -> edit.editform)"]
    ADMIN --> DEL["Delete Book (DeleteBook)"]
    ADMIN --> LIST["Display Books (cart.DisplayBooks)"]

    USER --> SEARCH["Search Catalog (SearchGui / user.searchgui)"]
    USER --> CART["My Cart & Browse (cart.DisplayBooks)"]

    ADD --> DB[("MySQL DB: libraryproject")]
    EDIT --> DB
    DEL --> DB
    LIST --> DB
    SEARCH --> DB
    CART --> DB
```

## Key Modules (`src/`)
- **`SignIn/`:** Account registration and login flows (`register.java`, `signUp.java`, `Admin_Register.java`).
- **`libraryproject/`:** Admin control panel (`Admin.java`, `AddBook.java`, `DeleteBook.java`, `Libraryproject.java`).
- **`edit/`:** Book lookup and metadata editing screens (`idbeforeedit.java`, `editform.java`).
- **`cart/` & `user/`:** Reader portal, catalog display, and search windows (`userwindow.java`, `DisplayBooks.java`, `searchgui.java`).
- **`javaapplication9/database/` & `projectprototype/`:** MySQL JDBC connection handlers and data access helpers (`dataBaseManager.java`, `Connec.java`, `BooksManager.java`, `UsersManger.java`).

## Tech Stack
- **Language & GUI:** Java (Swing, NetBeans Matisse Forms, `AbsoluteLayout`)
- **Database:** MySQL + `mysql-connector-java` (JDBC)
- **Build:** Apache Ant / NetBeans (`dist/Libraryproject.jar`)

## How to Run
1. Make sure **Java (JDK 8+ / JDK 17)** and **MySQL** are installed, with a local database named `libraryproject`.
2. Run the prebuilt JAR from the `dist/` directory:
   ```bash
   cd dist
   java -jar Libraryproject.jar
   ```
