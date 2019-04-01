## 1. Books
### 1.1.1. Add Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | AddBook          |
| Participating Actors     | Book Lender          |
| Goal      | To add a new book to Book Owner's list of books         |
| Trigger     | Book Owner clicks the "Add Book" button             |
| Precondition        |  Book owner has a title, author and ISBN to be added             |
| Postcondition      |  A new book is added to Book Owner's stand            |
| Basic Flow | <ul><li>System prompts Book Owner to enter title, author, description and ISBN for the book</li><li>Book owner enters a title, author, description and ISBN for the book/ Book owner scans barcode</li><li>System adds new book to Book Owner's list of books</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts |<a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.1.1">US 01.01.01</a> |
| Value | 2 |

### 1.2.1. Scan Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     |  ScanBook         |
| Participating Actors     | Book Lender          |
| Goal      | To get the description of the book by scanning the barcode         |
| Trigger     | Book Owner clicks the "Scan Book" button             |
| Precondition        |  Book Owner is on the "Add Book" page             |
| Postcondition      |  The book description gets filled up automatically            |
| Basic Flow | <ul><li>System opens camera and waits for a barcode to appear</li><li>Book owner points camera at the books barcode</li><li>System captures barcode and auto-fills the book description form</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.2.1">US 01.02.01</a> |
| Value | 5 |

### 1.3.1. Set Book Status
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | SetBookStatus          |
| Participating Actors     | Book Lender or Book Borrower         |
| Goal      | Sets appropriate status for book         |
| Trigger     |  <ul><li>Book Owner adds new book to list</li><li>Book gets requested</li><li>Book Lender accepts request</li><li>Book is borrowed by Book Borrower</li></ul>            |
| Precondition        |  Book is added to list by Book Owner             |
| Postcondition      |  Book has correct status            |
| Basic Flow | System sets book status to available, requested, accepted or borrowed |
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.3.1">US 01.03.01</a> |
| Value | 1 |

### 1.4.1. View List of Books Owned
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | ViewListOfBooksOwned          |
| Participating Actors     | Book Lender          |
| Goal      | To display a list of all books owned         |
| Trigger     | Book owner navigates to book list page             |
| Precondition        |  Book Lender's list of books is non empty             |
| Postcondition      |  The title and status of each book owned by Book Lender is shown            |
| Basic Flow | <ul><li>Book Lender navigates to book list page</li><li>List of books owned is shown</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.4.1">US 01.04.01</a> |
| Value | 2 |

### 1.5.1. View List of Books Owned Filtered By Status
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | ViewListOfBooksOwnedFilteredByStatus          |
| Participating Actors     | Book Lender          |
| Goal      | To display the list of books owned with a particular status         |
| Trigger     | Book Lender sets book list filter to a particular status             |
| Precondition        |  Book lender is on the book list page             |
| Postcondition      |  List of books with a particular status is displayed            |
| Basic Flow | <ul><li>Book lender sets list filter to particular status</li><li>List of books with particular status is displayed</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.5.1">US 01.05.01</a> |
| Value | 3 |

### 1.6.1. View and Edit Book Details
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | View and Edit Book Details         |
| Participating Actors     | Book Lender          |
| Goal      | To display and edit the details of a book         |
| Trigger     | Book Lender clicks on book list item/Book Lender clicks "Edit" button on details page             |
| Precondition        |  Book Lender has at least one book item in book list             |
| Postcondition      |  Details of a book is displayed/ Book details updated            |
| Basic Flow | <ul><li>Book Lender clicks on book list item</li><li>System displays book details</li><li>Book Lender clicks "Edit" button</li><li>System prompts book Lender to edit details of book</li><li>Book Lender clicks save</li><li>System displays updated book details</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.6.1">US 01.06.01</a> |
| Value | 2 | 

### 1.7.1. Delete Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | DeleteBook          |
| Participating Actors     | Book Lender          |
| Goal      | To delete a book from list of books owned         |
| Trigger     | Book Lender clicks the "Delete" button             |
| Precondition        |  Book Lender selects book to be deleted             |
| Postcondition      |  A book is deleted from book owner's list of books            |
| Basic Flow | <ul><li>Book lender navigates to book details screen</li><li>Book lender clicks the delete button</li><li>Book is deleted and system returns to book list screen</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#1.7.1">US 01.07.01</a> |
| Value | 2 |

## 2. User Profile
### 2.1.1. Create profile
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Create Profile          |
| Participating Actors     | New User          |
| Goal      | To create a profile with a unique username that has my contact information         |
| Trigger     | A new user clicks create profile    |
| Precondition        |   User does not have a profile            |
| Postcondition      |    User has a profile with unique username that contains their contact info          |
| Basic Flow | <ul><li>System Prompts new user for unique username<li>User enters a unique username<li>System prompts for contact information<li>User enters contact information<li>System creates a new user and signs them in|
| Exceptions |<ul><li>Entered username is not unique<li>User leaves username field empty<li>user leaves contact information empty| |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#2.1.1">US 02.01.01</a> |
| Value | 5 |



### 2.2.1. Edit Profile
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Edit Profile   |
| Participating Actors     | User          |
| Goal      | To edit the contact information on my profile|
| Trigger     | A user clicks edit contact information  |
| Precondition        |   User has a profile with incorrect contact info    |
| Postcondition      |    User has a profile with correct contact info         |
| Basic Flow |<ul><li>System prompts for updated contact information<li>User enters contact information<li>System updates information and returns to userpage |
| Exceptions |<ul><li>User leaves contact information blank |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#2.2.1">US 02.02.01</a> |
| Value | 3 |



### 2.3.1. Search For Profile
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Search For Profile   |
| Participating Actors     | User          |
| Goal      | To search for a user and have that profile displayed  |
| Trigger     | A user clicks search for user   |
| Precondition        |   Searchable profiles exist  |
| Postcondition      |    Profile of searched user is displayed         |
| Basic Flow |<ul><li>System prompts for searchable username<li>User enters username<li>System prompts for selection from similar username<li> User selects profile<li>System displays searched profile |
| Exceptions |<ul><li>User leaves search blank<li> Entered username doesn't match any users |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#2.3.1">US 02.03.01</a> |
| Value | 2 |



## 3. Searching
### 3.1.1. Search Keywords
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | searchKeywords          |
| Participating Actors     | Borrower          |
| Goal      | To search for available books using all keywords input         |
| Trigger     | Borrower clicks "Search" button            |
| Precondition        | Book has a description, Books are available               |
| Postcondition      | List of books whose description contains all keywords              |
| Basic Flow | <ul><li>Borrower inputs keywords into search bar</li><li>System displays list of books matching all keywords</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#3.1.1">US 03.01.01</a> |
| Value | 5 |

### 3.2.1. Search Available
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | searchAvailable          |
| Participating Actors     | Borrower          |
| Goal      | To search for available books         |
| Trigger     | <ul><li>Borrower selects "available" filter</li><li>Borrower clicks "search" button            |
| Precondition        | Book has a description, owner, username, and status. Book is available</li></ul>|
| Postcondition      | List of books available              |
| Basic Flow | <ul><li>Borrower selects "available" filter</li><li>Borrower clicks "search"</li><li>System displays list of all available books</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#3.2.1">US 03.02.01</a> |
| Value | 2 |

## 4. Requesting
### 4.1.1 Request Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Request Book          |
| Participating Actors     | Borrower          |
| Goal      | To request available book         |
| Trigger     | Borrower clicks "Request" button            |
| Precondition        | Book is available or Requested              |
| Postcondition      | Book status is changed to "Requested"              |
| Basic Flow | <ul><li>Borrower requests available book</li><li>Book status changes to "Requested"</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#4.1.1">US 04.01.01</a> |
| Value | 2 |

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
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#4.2.1">US 04.02.01</a> |
| Value | 1 |

### 4.3.1 Book Request Notification
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | BookRequestNotification          |
| Participating Actors     | Book Lender          |
| Goal      | Display notification of request on Book lender's book        |
| Trigger     | Someone requests book owned by Book Lender            |
| Precondition        | Status of book is available or requested               |
| Postcondition      | Book lender notified of request on a book             |
| Basic Flow | <ul><li>Someone requests book owned by Book lender</li><li>System displays notification of book request to Book lender</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#4.3.1">US 04.03.01</a> |
| Value | 3 |

### 4.4.1 View Requests
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | ViewRequests          |
| Participating Actors     | Book Lender          |
| Goal      | Display list of requests on a book        |
| Trigger     | Book Owner clicks status of book on book details page            |
| Precondition        |  There exists requests for the book               |
| Postcondition      | List of requests on a book displayed             |
| Basic Flow | <ul><li>Book lender navigates to book details page</li><li>Book lender clicks the status of the book</li><li>System displays list of requests along with the dates</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#4.4.1">US 04.04.01</a> |
| Value | 2 |

## 5. Accepting
### 5.1.1 Accept Request
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Accept Request   |
| Participating Actors     | Book lender |
| Goal      | To have a selected request accepted, and have all others declined |
| Trigger     | Owner clicks on view requests  |
| Precondition        |   There exists requests for the selected book  |
| Postcondition      |    The book status is changed to accepted and all other requests are cancelled      |
| Basic Flow |<ul><li>System displays all requests for the selected book<li>User selects a request to accept<li>System changes book status to accepted  |
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#5.1.1">US 05.01.01</a> |
| Value | 5 |


### 5.2.1 Decline Request
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Decline Request   |
| Participating Actors     | Book lender |
| Goal      | To have a selected request declined |
| Trigger     | Owner clicks on view requests  |
| Precondition        |   There exists requests for the selected book  |
| Postcondition      |    The book request is declined      |
| Basic Flow |<ul><li>System displays all requests for the selected book<li>User selects a request to decline<li>System cancels book request  |
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#5.2.1">US 05.02.01</a> |
| Value | 3 |


### 5.3.1 Request Notification
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Request Notification   |
| Participating Actors     | Book Borrower |
| Goal      | Be informed when request is accepted |
| Trigger     | Owner accepts my request  |
| Precondition        |   User has requested a book   |
| Postcondition      |   User is informed that their request is accepted |
| Basic Flow |<ul><li>System displays notification<li>User exits notification<\i><li>System cancels book request  |
| Exceptions | User no longer exists |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#5.3.1">US 05.03.01</a> |
| Value | 3 |

### 5.4.1 View Accepted Requests
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | View Accepted Requests   |
| Participating Actors     | User |
| Goal      | View list of borrowed books, each book showing it's description and owner username |
| Trigger     | User selects view accepted requests |
| Precondition        |   User has book requests that have been accepted   |
| Postcondition      |  List of borrowed books and information is shown |
| Basic Flow |System displays accepted borrow requests and the book information |
| Exceptions | User has no accepted borrow requests |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#5.4.1">US 05.04.01</a> |
| Value | 2 |


## 6. Borrowing
### 6.1.1 Hand Book Over
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Hand Book Over   |
| Participating Actors     | Book lender, Book borrower |
| Goal      | Book status is changed to borrowed |
| Trigger     | Book lender selects hand over book |
| Precondition        |   Book request has been accepted   |
| Postcondition      |  Notification sent to Book borrower |
| Basic Flow | <ul><li>System brings up scanner<li>User scans ISBN<li>System sends notification to the book borrower |
| Exceptions |  |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#6.1.1">US 06.01.01</a> |
| Value | 5 |


### 6.2.1 Receive Book
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Receive Book  |
| Participating Actors     | Book borrower |
| Goal      | Book status is changed to confirmed borrowed |
| Trigger     | Book borrower selects Receive book |
| Precondition        |   Notification received from book owner  |
| Postcondition      |  Book status is set to borrowed |
| Basic Flow | <ul><li>System brings up scanner<li>User scans ISBN<li>System sets book status as borrowed |
| Exceptions |  |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#6.2.1">US 06.02.01</a> |
| Value | 3 |


### 6.3.1 View Borrowed Books
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | View Borrowed Books |
| Participating Actors     | Book borrower |
| Goal      | View List of borrowed books, showing title, description and owner username |
| Trigger     | Book borrower selects view borrowed |
| Precondition        |   Borrower has borrowed books  |
| Postcondition      |  List of books borrowed is displayed |
| Basic Flow | System displays a list of books borrowed and their description/owner |
| Exceptions |  |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#6.3.1">US 06.03.01</a> |
| Value | 2 |

## 7. Returning
### 7.1.1 Return Book by Scanning
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | ReturnBookByScanning          |
| Participating Actors     | Book Borrower          |
| Goal      | Return book by scanning ISBN code        |
| Trigger     | Book Borrower clicks "Return Book" button            |
| Precondition        |  Scanned book exists on the list of books borrowed by Book Borrower               |
| Postcondition      | Notification sent to Book lender             |
| Basic Flow | <ul><li>Book Borrower clicks "Return Book" button</li><li>System opens camera</li><li>Book Borrower focuses camera onto ISBN code</li><li>System scans ISBN code and sends notification to Book lender</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#7.1.1">US 07.01.01</a> |
| Value | 5 |

### 7.2.1 Receive Book by Scanning
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | ReceiveBookByScanning          |
| Participating Actors     | Book Owner          |
| Goal      | Receive book by scanning ISBN code        |
| Trigger     | Book Owner clicks "Receive Book" button            |
| Precondition        |  Scanned book exists on the list of books lent by Book Owner               |
| Postcondition      | Status of books sets to available             |
| Basic Flow | <ul><li>Book Owner clicks the "Receive Book" button</li><li>System opens camera</li><li>Book Owner focuses camera onto ISBN code</li><li>System scans ISBN code and changes status of book to available</li></ul>|
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#7.2.1">US 07.02.01</a> |
| Value | 3 |

## 8. Photographs
### 8.1.1. Set Photograph
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | setPhotograph          |
| Participating Actors     | Book Owner          |
| Goal      | Attach a photograph to a book         |
| Trigger     | Book Owner clicks attach photo             |
| Precondition        | <ul><li>Logged in as an owner</li><li>Book has been uploaded</li></ul>|
| Postcondition      | <ul><li>Picture for book has been uploaded</li></ul>|
| Basic Flow | <ul><li>Owner clicks on a book</li><li>System brings up book information</li><li>Owner clicks "Upload Picture" button</li><li>System brings up interface for uploading a picture</li><li>Owner inputs a picture to upload</li><li>Owner presses "Set Picture" button</li><li>System sets the picture uploaded as the books picture</li></ul> |
| Exceptions | <ul><li>Invalid file type</li></ul>|
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#8.1.1">US 08.01.01</a> |
| Value | 5 |

### 8.2.1. Delete Photograph
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | deletePhotograph          |
| Participating Actors     | Book Owner          |
| Goal      | Delete a photograph of a book         |
| Trigger     | Book Owner clicks delete photo             |
| Precondition        | <ul><li>Logged in as an owner</li><li>Book has been uploaded and selected</li><li>There is a photo that has been uploaded for selected book</li></ul>|
| Postcondition      | <ul><li>Picture for book has been deleted</li></ul>|
| Basic Flow | <ul><li>Owner clicks on a book</li><li>System brings up book information</li><li>Owner clicks on a picture</li><li>System brings up picture and interface for the picture</li><li>Owner presses "Delete" button</li><li>System deletes the picture</li></ul> |
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#8.2.1">US 08.02.01</a> |
| Value | 3 |

### 8.3.1. View Photograph
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | View Photograph          |
| Participating Actors     | Book Borrower          |
| Goal      | View a books photograph         |
| Trigger     | Book Borrower clicks photo             |
| Precondition        | <ul><li>Logged in as a borrower</li><li>Book has been selected</li><li>There is a photo that has been uploaded for selected book</li></ul>|
| Postcondition      | <ul><li>Picture has been viewed</li></ul>|
| Basic Flow | <ul><li>User clicks on a book</li><li>System brings up book information</li><li>User clicks on a picture</li><li>System brings up picture</li></ul> |
| Exceptions | |
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#8.3.1">US 08.03.01</a> |
| Value | 2 |

## 9. Location
### 9.1.1. Set Location
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Set Location          |
| Participating Actors     | Book Owner          |
| Goal      | To specify a geo location for a borrower to get the book         |
| Trigger     | Book Owner clicks the "Set Location" button             |
| Precondition        | <ul><li>Logged in as the owner of the specific book</li><li>There is an accepted borrower for a specific book</li></ul> |
| Postcondition      | <ul><li>A valid geological location has been inputted</li><li>Owner hits the "Send Location" button</li></ul>|
| Basic Flow | <ul><li>Owner clicks on a book with an accepted borrower</li><li>System brings up book information</li><li>Owner clicks "Set Location" button</li><li>System brings up a location interface where geological location can be inputted</li><li>Owner inputs a location</li><li>Owner presses the "Send Location" button</li><li>System has location inputted so a user can easily look it up</li></ul> |
| Exceptions | <ul><li>Invalid Location</li><li>No accepted borrower</li></ul>|
| Notes | Must be able to input proper geological coordinates|
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#9.1.1">US 09.01.01</a> |
| Value | 5 |

### 9.2.1. Get Location
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Get Location          |
| Participating Actors     | Book Borrower          |
| Goal      | To get a geo location to meet and borrow a book         |
| Trigger     | Book Borrower clicks the "Get Location" button             |
| Precondition        | <ul><li>Logged in as a borrower</li><li>The borrower has been accepted by the owner</li><li>The owner has already inputted a geological location</li></ul> |
| Postcondition      | <ul><li>Location is displayed</li></ul>|
| Basic Flow | <ul><li>User clicks on a book that has been accepted by the owner</li><li>System brings up book information</li><li>User clicks "Get Location" button</li></ul> |
| Exceptions | <ul><li>No Location</li><li>Not accepted</li></ul>|
| Notes | |
| Related Artifacts | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#9.2.1">US 09.02.01</a> |
| Value | 5 |


## 10. Rating
### 10.1.1. Rate Borrower
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Rate Borrower          |
| Participating Actors     | Book Owner          |
| Goal      | Rate borrower on a scale         |
| Trigger     | Click on rating            |
| Precondition        | Borrower has borrowed from owner               |
| Postcondition      | Updated borrower rating              |
| Basic Flow | <ul><li>Owner rates Borrower</li><li>Borrower rating updated on their profile</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#10.1.1">US 10.01.01</a> |
| Value | 2 |

### 10.2.1. Rate Owner
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | Rate Owner          |
| Participating Actors     | Borrower          |
| Goal      | Rate owner on a scale         |
| Trigger     | Click on rating            |
| Precondition        | Borrower has borrowed from owner               |
| Postcondition      | Updated owner rating              |
| Basic Flow | <ul><li>Borrower rates owner</li><li>Owner rating updated on their profile</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#10.2.1">US 10.02.01</a> |
| Value | 2 |

### 10.3.1. List of Best Owners 
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | List of Best Owners          |
| Participating Actors     | User          |
| Goal      | Display list of owners by rating        |
| Trigger     | Click on filter by rating            |
| Precondition        |                |
| Postcondition      | List is displayed organized in descending order of ratings              |
| Basic Flow | <ul><li>User filters owners by rating</li><li>System displays reorganized list of owners</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#10.3.1">US 10.03.01</a> |
| Value | 2 |

### 10.4.1. List of Best Borrowers 
| **Title** | **Description** |
|-----------------|:-------------|
| Name     | List of Best Borrowers          |
| Participating Actors     | Book Owner          |
| Goal      | Display requests list in order of highest rated borrowers        |
| Trigger     |            |
| Precondition        | Books have been requested from the owner               |
| Postcondition      | Request list is ordered              |
| Basic Flow | <ul><li>Owner opens requests list</li><li>System displays descending order list of highest rated borrowers</li></ul>|
| Exceptions | |
| Notes | |
| Related Artificants | <a href="https://github.com/cmput301w19t23/BooKeep/wiki/User-Stories#10.4.1">US 10.04.01</a> |
| Value | 2 |