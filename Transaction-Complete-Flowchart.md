```mermaid
flowchart TD
    A[Start] --> B{Get Open Order Record}
    B -->|Exists| C(Check User ID)
    B -->|Does Not Exist| Z1(Return Error - Nonmatching TID)

    C -->|User ID Matches| D{Check Payment Record Exists}
    C -->|User ID Does Not Match| Z2(Return Error - Wrong User ID)

    D -->|Exists| Z3(Return - Payment Already Exists)
    D -->|Does Not Exist| E{Fetch Gateway Configuration}

    E --> F{Execute SDK Check Status}
      
    F -->|Status: PAYMENT_CREATED| G{Determine Status & SDK Response}
    F -->|Status: Not Created| Z4(Return Error - Cannot Fetch Order Details)

    G -->|Successful/Captured| H{Check Amounts Match}
    G -->|Rejected| Z5(Return & Set Failed Status)
    G -->|Not Approved| Z6(Return Error - Payment Not Cleared)
    
    H -->|Match| I{Save Payment and Trigger Events}
    H -->|Mismatch| Z7(Return Error - Amount Mismatch)
    
    I --> J[Update Open Orders & Deliver Payment]
    J --> K{Delivery Check}
    
    K -->|Success| L[Return Success URL]
    K -->|Failure| Z8(Return with Event Trigger - Delivery Error)

```