# Loan Book Flow Diagram

```mermaid
sequenceDiagram
    participant Client as Client
    participant Handler as Handler
    participant Service as Service
    participant Repository as Repository
    participant DB as Database


        Note over Handler,DB: Server (Backend)


    Client->>Handler: POST /books/:id/loan<br/>(with auth token)

    Note over Handler: Middleware & Request Validation
    Handler->>Handler: 1. Auth Middleware:<br/>Validate JWT token<br/>Set user context
    alt Invalid token
        Handler-->>Client: 401 Unauthorized
    end

    Handler->>Handler: 2. RBAC Middleware:<br/>Check "loan_book" permission
    alt No permission
        Handler-->>Client: 403 Forbidden
    end

    Handler->>Handler: 3. Parse book ID from URL
    alt Invalid book ID
        Handler-->>Client: 400 Bad Request
    end

    Handler->>Handler: 4. Get user ID from context
    alt User ID missing
        Handler-->>Client: 401 Unauthorized
    end

    Handler->>Service: LoanBook(bookID, userID)

    Note over Service: Business Logic Validation
    Service->>Repository: FindByID(bookID)
    Repository->>DB: FindByID()
    DB-->>Repository: Book data
    Repository-->>Service: Book

    alt Book not found
        Service-->>Handler: ErrNotFound
        Handler-->>Client: 404 Not Found
    end

    Service->>Service: Check: Book has inventory tracking?
    alt No inventory (TotalCopies == nil)
        Service-->>Handler: ErrNoInventoryTracking
        Handler-->>Client: 400 Bad Request
    end

    Service->>Repository: CountActiveLoans(bookID)
    Note over Repository: Auto-return expired reservations
    Repository->>DB: CountActiveLoans()
    DB-->>Repository: Active loans count
    Repository-->>Service: activeLoans count

    Service->>Service: Check: Available copies > 0?
    alt No available copies
        Service-->>Handler: ErrNoAvailableCopies
        Handler-->>Client: 400 Bad Request
    end

    Service->>Repository: FindActiveLoanByBookAndUser(bookID, userID)
    Note over Repository: Auto-return expired reservations
    Repository->>DB: FindActiveLoanByBookAndUser()
    DB-->>Repository: Loan or not found
    Repository-->>Service: Existing loan or ErrNotFound

    alt Existing loan found
        alt Loan type is "reserve"
            Note over Service: Convert reservation to loan
            Service->>Service: Update loan due date +2 days
            Service->>Repository: Update(loan)
            Repository->>DB: Update()
            DB-->>Repository: Updated loan
            Repository-->>Service: Updated loan
        else Loan type is "borrow"
            Service-->>Handler: ErrAlreadyHasActiveLoan
            Handler-->>Client: 400 Bad Request
        end
    else No existing loan
        Service->>Service: Create loan: due date in 2 days
        Service->>Repository: Create(loan)
        Repository->>DB: Create()
        DB-->>Repository: Created loan
        Repository-->>Service: Created loan
    end

    Service-->>Handler: Loan
    Handler-->>Client: 201 Created { loan }
```
