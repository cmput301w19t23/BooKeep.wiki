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

### 1.5.1. View List of Books Owned Filtered By Status
| **Ttitle** | **Description** |
|-----------------|:-------------|
| Name     | ViewListOfBooksOwnedFilteredByStatus          |
| Participating Actors     | Book Owner          |
| Goal      | To display the list of books owned with a particular status         |
| Trigger     | Book Owner sets book list filter to a particular status             |
| Precondition        |  Book owner is on the book list page             |
| Postcondition      |  List of books with a particular status is displayed            |
| Basic Flow | <ul><li>Book owner sets list filter to particular status</li><li>List of books with particular status is displayed</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts |[US 01.05.01]() |



## 3. Searching
### 3.1.1. Search Keywords
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Search Keywords          |
| Participating Actors     | Borrower          |
| Goal      | To search for available books using all keywords input         |
| Trigger     | Borrower clicks "Search" button            |
| Precondition        | Book has a description, Books are available               |
| Postcondition      | List of books whose description contains all keywords              |
| Basic Flow | <ul><li>Borrower inputs keywords into search bar</li><li>System displays list of books matching all keywords</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants |[US 03.01.01]() |

### 3.2.1. Search Available
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Search Available          |
| Participating Actors     | Borrower          |
| Goal      | To search for available books         |
| Trigger     | <ul><li>Borrower selects "available" filter</li><li>Borrower clicks "search" button            |
| Precondition        | Book has a description, owner, username, and status. Book is available</li></ul>|
| Postcondition      | List of books available              |
| Basic Flow | <ul><li>Borrower selects "available" filter</li><li>Borrower clicks "search"</li><li>System displays list of all available books</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants |[US 03.02.01]() |

## 4. Requesting
### 4.1.1 Request Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Request Book          |
| Participating Actors     | Borrower          |
| Goal      | To request available book         |
| Trigger     | Borrower clicks "Request" button            |
| Precondition        | Book is available               |
| Postcondition      | Book status is changed to "Requested"              |
| Basic Flow | <ul><li>Borrower requests available book</li><li>Book status changes to "Requested"</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants |[US 04.01.01]() |

### 4.2.1 View Requested
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | View Requested          |
| Participating Actors     | Borrower          |
| Goal      | View a list of books borrower requested        |
| Trigger     | Borrower clicks "List Requested" button            |
| Precondition        | There are books requested in a list               |
| Postcondition      | List of books requested displayed             |
| Basic Flow | <ul><li>Borrower selects "Requested List"</li><li>System displays list of requested books</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants |[US 04.02.01]() |