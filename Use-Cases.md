## 1. Books
### 1.1.1. Add Book
| **Ttitle** | **Description** |
|-----------------|:-------------|
| Name     | AddBook          |
| Participating Actors     | Book Owner          |
| Goal      | To add a new book to Book Owner's list of books         |
| Trigger     | Book Owner clicks the "Add Book" button             |
| Precondition        |  Book owner has a title, author and ISBN to be added             |
| Postcondition      |  A new book is added to Book Owner's list of books            |
| Basic Flow | <ul><li>System prompts Book Owner to enter title, author, description and ISBN for the book</li><li>Book owner enters a title, author, description and ISBN for the book/ Book owner scans barcode</li><li>System adds new book to Book Owner's list of books</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts |[US 01.01.01]() |

### 1.2.1. Scan Book
| **Ttitle** | **Description** |
|-----------------|:-------------|
| Name     |  ScanBook         |
| Participating Actors     | Book Owner          |
| Goal      | To get the description of the book by scanning the barcode         |
| Trigger     | Book Owner clicks the "Scan Book" button             |
| Precondition        |  Book Owner is on the "Add Book" page             |
| Postcondition      |  The book description gets filled up automatically            |
| Basic Flow | <ul><li>System opens camera and waits for a barcode to appear</li><li>Book owner points camera at the books barcode</li><li>System captures barcode and auto-fills the book description form</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts |[US 01.02.01]() |

### 1.3.1. Set Book Status
| **Ttitle** | **Description** |
|-----------------|:-------------|
| Name     | SetBookStatus          |
| Participating Actors     | Book Owner or Book Borrower         |
| Goal      | Sets appropriate status for book         |
| Trigger     |  <ul><li>Book Owner adds new book to list</li><li>Book gets requested</li><li>Book Owner accepts request</li><li>Book is borrowed by Book Borrower</li></ul>            |
| Precondition        |  Book is added to list by Book Owner             |
| Postcondition      |  Book has correct status            |
| Basic Flow | System sets book status to available, requested, accepted or borrowed |
| Exceptions | |
| Notes | |
| Related Artifacts |[US 01.03.01]() |

### 1.4.1. View List of Books Owned
| **Ttitle** | **Description** |
|-----------------|:-------------|
| Name     | ViewListOfBooksOwned          |
| Participating Actors     | Book Owner          |
| Goal      | To display a list of all books owned         |
| Trigger     | Book owner navigates to book list page             |
| Precondition        |  Book Owner's list of books is non empty             |
| Postcondition      |  The title and status of each book owned by Book Owner is shown            |
| Basic Flow | <ul><li>Book owner navigates to book list page</li><li>List of books owned is shown</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts |[US 01.04.01]() |