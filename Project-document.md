# FUNCTIONAL SPECIFICATIONS
## Product
### Add 
```mermaid
flowchart TD
    B[Category] --add--> A[Product] --add--> C[Clothing] --add--> E1[Inventory]
    A[Product] --add--> D[Book] --add-->E1
```

## Order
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
## Campaign module
a)