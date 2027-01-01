# HomeLibrary

### Your books. Your shelves. Your reading history.

A  personal, cloud-based home library management system built for organizing physical books, tracking reading experiences, and finding exactly where every book is stored.

HomeLibrary is designed for families who share a book collection but want to maintain individual ownership, ratings, and reviews.

**Project status:** Early development | Database prototype operational

---

## Features

### Book Management

- Register books using ISBN or manual entry.
- Automatically retrieve book metadata from Open Library (planned).
- Store titles, authors, ISBNs, and cover images.
- Track multiple physical copies of the same title.
- Assign each physical copy to an owner.
- Search books by title, author, ISBN, owner, or location.

### Smart Book Locations

HomeLibrary tracks individual shelves, cabinets, and storage boxes.

The initial library contains **42 storage locations**:

| Storage area | Locations | Description |
|---|---:|---|
| HyllaLinnea | 6 | Shelves numbered from top to bottom |
| NPSovrum | 30 | Five sections with six shelves each |
| Attic | 3 | Storage boxes Vind1–Vind3 |
| Carport storage | 3 | Storage boxes Car4–Car6 |
| **Total** | **42** | |

In NPSovrum, sections 2 and 4 contain glass cabinets on shelves 1–3 and wooden cabinets on shelves 4–6.

Each physical book can be assigned to a specific location.

### QR Code Identification

Every physical book copy receives a unique identifier.

Planned functionality:

1. Generate a QR code for each book.
2. Print a small label.
3. Attach the label to the book.
4. Scan it using a smartphone.
5. Open the book's information, location, and reading history.

QR codes will remain valid even when books are moved between shelves.

### Personal Reading History

Each family member can maintain their own reading history:

- Reading status
- Personal rating (1–5)
- Reading date
- Written review
- Personal notes

Multiple users can review the same book independently.

### Family Library

HomeLibrary supports multiple users sharing one collection.

| Permission | Administrator | Member |
|---|---|---|
| View shared books | Yes | Yes |
| Register own books | Yes | Yes |
| Edit own book copies | Yes | Yes |
| Edit other users' copies | Yes | No |
| Write personal reviews | Yes | Yes |
| Edit another user's reviews | No | No |
| Manage storage locations | Yes | No |

Access control is implemented using Supabase Authentication and PostgreSQL Row Level Security.

---

## Technology Stack

| Component | Technology |
|---|---|
| Database | PostgreSQL |
| Backend services | Supabase |
| Authentication | Supabase Auth |
| Security | Row Level Security (RLS) |
| Frontend | JavaScript, HTML, CSS (planned) |
| Book metadata | Open Library API (planned) |
| Barcode scanning | Smartphone camera (planned) |
| QR code generation | Planned |
| Hosting | Cloud hosting (to be selected) |
| Version control | GitHub |

The application is intended to work on both iPhone and Android through a mobile-friendly web interface.

---

## Database Architecture

HomeLibrary currently uses six main tables.

| Table | Purpose |
|---|---|
| `libraries` | Shared library collections |
| `library_members` | Users, memberships, and roles |
| `locations` | Shelves, cabinets, and storage boxes |
| `books` | Book metadata |
| `book_copies` | Physical copies, ownership, and locations |
| `reviews` | Personal ratings and reading experiences |

### Book Registration

A PostgreSQL function, `register_book()`, creates a book record and a physical copy in a single transaction.

The function:

1. Identifies the authenticated user.
2. Verifies library membership.
3. Validates the selected storage location.
4. Creates the book metadata record.
5. Creates the physical book copy.
6. Assigns ownership to the authenticated user.
7. Generates a unique identifier for the copy.

---

## Development Progress

### Completed

- [x] Supabase project created
- [x] PostgreSQL database initialized
- [x] Six database tables created
- [x] Two user accounts configured
- [x] Shared library created
- [x] 42 physical storage locations registered
- [x] Initial RLS policies implemented
- [x] Administrator location permissions tested
- [x] Shared book visibility tested
- [x] Unauthorized modification of another user's copy blocked
- [x] First physical book successfully registered
- [x] Database book search tested

### In Progress

- [ ] Complete security review and permission testing
- [ ] Create the web application
- [ ] Implement user login
- [ ] Display the shared book collection
- [ ] Build a book registration form
- [ ] Add ISBN lookup through Open Library

### Planned

- [ ] ISBN barcode scanning using smartphone cameras
- [ ] Book cover display
- [ ] Personal ratings and reviews
- [ ] QR code label generation
- [ ] QR code scanning
- [ ] Book relocation interface
- [ ] Advanced search and filtering
- [ ] CSV export and backup
- [ ] Mobile-friendly deployment

---

## Example Book

The first successfully registered book is:

| Field | Value |
|---|---|
| Title | About a Boy |
| Author | Nick Hornby |
| ISBN | 0-140-28567-0 |
| Location | NPSovrum, Section 2, Shelf 1 |
| Storage type | Glass cabinet |

This book is used to validate database registration, ownership, and location tracking.

---

## Security

HomeLibrary uses Supabase Authentication and PostgreSQL Row Level Security.

The intended security model ensures that:

- Only authorized library members can access the collection.
- Members can register and manage their own physical books.
- Administrators can manage shared storage locations.
- Users can maintain independent reading reviews.
- Unauthorized changes to another user's physical copies are blocked.

**Security status:** Initial policies and selected permission tests are complete. Further security validation is required before public deployment.

Never commit database passwords, service-role keys, private API keys, or other secrets to this repository.

---

## Project Roadmap

**Phase 1: Database**

Create the database structure, authentication, and access controls.

**Phase 2: Web Application**

Build a responsive interface for managing books and storage locations.

**Phase 3: Smartphone Integration**

Implement ISBN scanning and QR code identification.

**Phase 4: Reading Experience**

Add personal ratings, reviews, and reading history.

**Phase 5: Deployment**

Deploy the application and make it accessible from iPhone and Android.

---

## Author

**Nicklas Bonander**

GitHub: [@nib007](https://github.com/nib007)

---

## License

No license has been selected.

This repository is currently intended for personal development and family use.
