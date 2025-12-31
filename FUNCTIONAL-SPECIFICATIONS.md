
# Product
## Add 
```mermaid
flowchart TD
    B[Category] --add--> A[Product] --add--> C[Clothing] --add--> E1[Inventory]
    A[Product] --add--> D[Book] --add-->E1
```

# Order
```mermaid
flowchart TD
  U([User]) --Add--> C[Cart]

  subgraph PF[" "]
    direction TB
    P[Payment]
    Check{Check payment?}
    I[Inventory]
    O[Order]
  end

  C --> P
  P -- -quantity product--> I
  P --> Check
  Check --Fail: +quantity product--> I
  Check --Success: Add--> O
```
# Campaign module
## Create
```mermaid
flowchart TD
    Start([User Initiates Create Campaign]) --> InputData[Input Name, Start Date, End Date, Budget]
    InputData --> ValidateDates{Is End Date > Start Date?}
    
    %% Date Validation
    ValidateDates -- No --> ErrorDate[Show Error: 'End Date must be after Start Date']
    ErrorDate --> InputData
    
    %% Name Validation
    ValidateDates -- Yes --> CheckName[Query DB: Check for existing Active Campaign with same Name]
    CheckName --> DuplicateFound{Duplicate Found?}
    
    DuplicateFound -- Yes --> ErrorName[Show Error: 'Campaign Name already exists']
    ErrorName --> InputData
    
    %% Success Path
    DuplicateFound -- No --> CreateEntity[Construct Campaign Entity]
    CreateEntity --> SetStatus[Set Status = ACTIVE]
    SetStatus --> SaveDB[(Save to Database)]
    
    SaveDB --> Success([End: Campaign Created])
```