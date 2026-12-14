### **This is an explicit list for all the figures used in the report of ICT sba project, 2027 DSE**
### Author: Clifford, Wu Jia An



##### 1.1

```mermaid
graph LR
    SYS["Opera ticket booking system"] --> FE["Front-end pages<br/>(browser)"]
    SYS --> BE["Back-end<br/>serv.js (Express)"]
    FE --> F1["main/<br/>home menu"]
    FE --> F2["search/<br/>search.js, sort.js, search-index.js"]
    FE --> F3["book/<br/>book.js, seats.js"]
    FE --> F4["auth/, reset/<br/>sign up, sign in, reset"]
    FE --> F5["pay/, OrderConfirm/<br/>review, pay, confirm"]
    FE --> F6["settings/<br/>wallet, orders, refund"]
    FE --> F7["toolkit/<br/>admin tools"]
    FE --> F8["common/home-link.js<br/>shared Home link"]
    BE --> B1["serv-auth<br/>sign up, verify, sign in, reset"]
    BE --> B2["serv-main<br/>operas, seat map, payment,<br/>refund, wallet, admin"]
    BE --> B3["serv-utils<br/>hash, IDs, e-mails,<br/>validatePassword, Queue"]
    B1 --> Q["queries.js<br/>all SQL statements"]
    B2 --> Q
    Q --> DB[("PostgreSQL")]
```

*Fig.0*, project structure highlighting each file's role.

```mermaid
flowchart LR
    subgraph BR["Browser(front-end)"]
        direction TB
        P1[Visitor pages:<br/>home, search, book, pay,<br/>order confirmation, settings]
        P2[Sign-in pages:<br/>auth, reset]
        P3[Admin pages:<br/>toolkit, seats-admin]
        LS[(localStorage:<br/>user name, chosen seats,<br/>order being shown)]
    end
    subgraph SV["Server (Node.js and Express)"]
        direction TB
        R1[serv-auth:<br/>sign up, verify, sign in, reset]
        R2[serv-main:<br/>operas, seat map, payment,<br/>refund, wallet, admin]
        R3[serv-utils:<br/>password hash, ids,<br/>ticket queue, emails]
        Q[queries.js:<br/>SQL statements]
    end
    DB[(PostgreSQL database)]
    MS[MailerSend<br/>email service]
    BR -- "fetch, JSON" --> SV
    R1 --> Q
    R2 --> Q
    Q --> DB
    R1 --> R3
    R2 --> R3
    R3 -- "verification, reset,<br/>order emails" --> MS
```

*Fig.1* system Architecture.
Data stored in the database are fetched by back-end *Express* server but not directly by the front-end client-side browser.
- All queries were stored in `queries.js`;
- All emails are sent through  *Mailersend* api;
Note that an `exec` function in `child_process` is used in `serv.js`, so when the server starts, the front-end page will show up in the user's default browser


##### 3.0


```mermaid
graph LR
    L0["Level 0<br/>Opera ticket booking system"]
    L0 --> P1["1 Read login state"]
    L0 --> P2["2 Main menu loop"]
    P2 --> P21["2.1 Display menu"]
    P2 --> P22["2.2 Get choice"]
    P2 --> P23["2.3 Run chosen module"]
    P2 --> P24["2.4 Return to home page"]
    P23 --> S["S Search and book"]
    P23 --> A["A Authenticate"]
    P23 --> M["M Manage account"]
    P23 --> D["D Admin tools"]
    S --> S3["S3 Rank operas"]
    S --> S6["S6 Choose seats"]
    S --> S8["S8 Review and pay"]
    S3 --> S31["S3.1 Exact match"]
    S3 --> S32["S3.2 Partial matches"]
    S3 --> S33["S3.3-S3.6 Score each opera"]
    S3 --> S37["S3.7 Quick sort"]
    S6 --> S61["S6.1 Load seat map"]
    S6 --> S62["S6.2-S6.7 Pick seats, max 8"]
    S8 --> S81["S8.1 Validate"]
    S8 --> S82["S8.2-S8.3 Lock and check seats"]
    S8 --> S84["S8.4 Calculate price"]
    S8 --> S85["S8.5-S8.6 Check balance, save"]
```
*Fig.2.0* Stepwise refinement tree (levels 0-3); steps are written out in section 3.0.0 of the report.


```mermaid
flowchart LR
    A([3.1 Enter<br/>home page])-->B[3.2 Search<br/>and Browse]
    B-->C[3.3 choose <br/>a performance and seats]
    C-->D{signed in?}
    D-->|No|E[3.4 signup,<br/>verify,signin]
    E--back to the seats-->C
    D--Yes-->F[3.5 Review and pay]
    F-->G([3.6 Order<br/>confirmation])
    G-->H([3.7 wallet,orders,<br/>refund,gift code])
    H-->A
    A-.dev link.->I[3.8 admin toolkit]
```
*Fig.2*,  user's journey.
The arrow from 3.4 to 3.3 shows that after signing in , the user returns to the seat page with the chosen seats restored.


```mermaid
flowchart TD
    A([Start]) --> B[Read login state from localStorage]
    B --> C[/Display home page menu/]
    C --> D[/Get user's choice/]
    D --> E{Leave site?}
    E -->|Yes| Z([End])
    E -->|No| F{choice?}
    F -->|search/book now| S[[Search and book<br/>module S]]
    F -->|sign in/up| AU[[Authenticate<br/>module A]]
    F -->|settings| M[[Manage account<br/>module M]]
    F -->|log out| L[Clear stored user data]
    F -->|dev page| P{Password correct?}
    P -->|Yes| AD[[admin tools<br/>module D]]
    P -->|No| W[/show refusal message/]
    S --> R[return to home page]
    AU --> R
    M --> R
    L --> R
    AD --> R
    W --> R
    R --> C
```

*Fig.2.1* Flowchart of Level 1, steps 1-2.4: the main menu loop (section 3.0.0 of the report)

```mermaid
flowchart TD
    A([Start: search page]) --> B[Request operas <br/> performances]
    B --> C[Group rows into one record per opera<br/>hash table]
    C --> D{Search text empty?}
    D -->|Yes| E[Keep all operas in original order]
    D -->|No| D1[Find exact match by binary search<br/>and partial matches by linear search]
    D1 --> F[Take first opera]
    F --> G{Exact match?}
    G -->|Yes| G1[score = -2]
    G -->|No| H{Partial match?}
    H -->|Yes| H1[score = -1]
    H -->|No| H2[score = Levenshtein distance]
    G1 --> I{More operas?}
    H1 --> I
    H2 --> I
    I -->|Yes| F2[Take next opera]
    F2 --> G
    I -->|No| J[Quick sort by score<br/>ties keep original order]
    E --> K[/Show 3 operas per page/]
    J --> K
    K --> N[/Get user action/]
    N --> Q{Action?}
    Q -->|Next or Previous| R[Change page number]
    R --> K
    Q -->|sort option| T[Sort with that option's algorithm:<br/>merge, insertion, bubble or selection]
    T --> K
    Q -->|click an opera| O[Store opera, performance and time<br/>in localStorage]
    O --> P([Go to Choose seats])
```

*Fig.2.2* Flowchart of S3 Rank operas, with S4 paging and sorting


```mermaid 
flowchart TD
    A([Start: booking page]) --> B[Read chosen opera and performance<br/>from localStorage]
    B --> C[Request seat map<br/>POST /seatMap]
    C --> D{pendingSeats stored?}
    D -->|Yes| D1[Restore stored seats<br/>reload drops any no longer idle]
    D -->|No| E[/Display seat grid and total/]
    D1 --> E
    E --> F[/Get user action/]
    F --> G{Action?}
    G -->|click idle seat| H{Seat already chosen?}
    H -->|Yes| H1[Remove seat]
    H -->|No| I{8 seats already chosen?}
    I -->|Yes| I1[/Show at-most-8 message/]
    I -->|No| I2[Add seat as adult ticket]
    G -->|change ticket type| J[Update that seat's ticket type]
    G -->|refresh| K[Reload seat map<br/>drop seats no longer idle]
    H1 --> T[Recalculate prices and total]
    I2 --> T
    J --> T
    K --> T
    T --> E
    I1 --> E
    G -->|Confirm| L{At least 1 seat?}
    L -->|No| L1[/Show select-a-seat message/]
    L1 --> E
    L -->|Yes| N{Signed in?}
    N -->|No| N1[Save pendingSeats and returnTo]
    N1 --> N2([Go to sign-in page])
    N -->|Yes| O[Save details: seats, prices, total]
    O --> P([Go to review page])
```
*Fig.2.3* Flowchart of S6 Choose seats: toggle, 8-seat limit, ticket type, refresh and Confirm



##### 3.3

```mermaid
flowchart LR
 I([Idle])--'user clicks'-->S[Selected]
 S--'user clicks again'-->I
 S--"payment succeeds"-->B[Booked]
 B-- 'order refunded'--> I
 I--"admin blocks"-->U[unavailable]
 U--'admin unblocks'-->I
```

*Fig.3* seat states.  
note that the admin cannot block a booked seat


##### 3.4

```mermaid
flowchart TD
    A([Press Confirm]) --> B{Signed in?}
    B -- Yes --> Z([Review and pay])
    B -- No --> C[Message, then<br/>sign-in page]
    C --> D{Has an account?}
    D -- No --> E[Sign up:<br/>check password rules]
    E --> F[Save account with<br/>salted hash, send email]
    F --> G[user opens the<br/>link in the email]
    G --> H[Account verified,<br/>wallet created]
    H --> I
    D -- Yes --> I[Sign in]
    I --> J{Verified and<br/>password correct?}
    J -- No --> K[/Show message/] --> I
    J -- Yes --> L[Remember user<br/>in localStorage]
    L --> M([Back to the seat page,<br/>seats restored])
```

*Fig.4* Flowchart of A1-A3 (sign up, verify, sign in) and S7 (return to the seats)




##### 3.5

```mermaid
flowchart TD
    A([Continue pressed]) --> B{Input valid?<br/>1-8 different seats,<br/>known ticket types}
    B -- No --> X1[/Reject 400/]
    B -- Yes --> C[Begin<br/>transaction]
    C --> D[Lock the chosen<br/>seat rows]
    D --> E{Seat already<br/>booked?}
    E -- Yes --> X2[/Roll back,<br/>409 seat_taken/]
    E -- No --> F{Seat made<br/>unavailable?}
    F -- Yes --> X3[/Roll back,<br/>409 seat_blocked/]
    F -- No --> G{Wheelchair ticket on<br/>ordinary seat?}
    G -- Yes --> X4[/Roll back, 400/]
    G -- No --> H[Calculate prices on<br/>the server: zone price<br/>x multiplier, total]
    H --> I{Balance at least<br/>the total?}
    I -- No --> X5[/Roll back,<br/>insufficientBalance/]
    I -- Yes --> J[Save order, reduce wallet,<br/>save wallet record]
    J --> K[Queue the seats;<br/>save one ticket<br/>per queued seat]
    K --> L[Commit]
    L --> M([Order number<br/>and tickets])
```

*Fig.5* Flowchart of S8 Review and pay (S8.1-S8.6): every rejected branch ends before any money is taken



```mermaid
graph LR
    A[response to the processing page] --> B[success]
    A --> C[conflict 409<br/>a seat was just taken]
    A --> D[insufficient wallet balance]
    A --> E[any other errors]

    B --> B1[store order number, total<br/>and tickets in localStorage]
    B1 --> B2[proceed to confirmation page 3.6]

    C --> C1[back to booking page<br/>without charge]

    D --> D1[cancelled order]
    D1 --> D2[back to home page]

    E --> E1[back to home page]
```
*Fig.6* response to the processing page



##### 3.7

```mermaid
flowchart TD
    A([Refund pressed]) --> B[Begin<br/>transaction]
    B --> C[Find the user's order<br/>and lock it]
    C --> D{Order found?}
    D -- No --> X1[/Roll back,<br/>not_found/]
    D -- Yes --> E{Status is<br/>COMPLETED?}
    E -- No --> X2[/Roll back,<br/>not_refundable/]
    E -- Yes --> F[Add the amount<br/>back to the wallet]
    F --> G[Mark order REFUNDED,<br/>set voided_at on tickets]
    G --> H[Save the<br/>refund record]
    H --> I[Commit]
    I --> J[Send refund email;<br/>failure does not undo the refund]
    J --> K([Show new balance])
```

*Fig.7* Flowchart of M2 Refund an order. After the refund the seats are idle again (Fig.3).


##### 4

```mermaid
flowchart TD
    A([Start]) --> B[i = 0]
    B --> C{i < n - 1?}
    C -- No --> Z([End])
    C -- Yes --> D[shortest = i, j = i + 1]
    D --> E{j < n?}
    E -- Yes --> F{duration j < duration shortest?}
    F -- Yes --> G[shortest = j]
    F -- No --> H[j = j + 1]
    G --> H
    H --> E
    E -- No --> I{shortest is not i?}
    I -- Yes --> J[Swap item i and item shortest]
    I -- No --> K[i = i + 1]
    J --> K
    K --> C
```

*Fig.8* Selection sort (sort by duration)

```mermaid
flowchart TD
    A([Start]) --> B[i = 1]
    B --> C{i < n?}
    C -- No --> Z([End])
    C -- Yes --> D[key = item i, j = i - 1]
    D --> E{j at least 0 and time of item j later than key?}
    E -- Yes --> F[Move item j one place right, j = j - 1]
    F --> E
    E -- No --> G[Put key at position j + 1]
    G --> H[i = i + 1]
    H --> C
```

*Fig.9* Insertion sort (sort by show time)

```mermaid
flowchart TD
    A([mergeSort of a list]) --> B{Length at most 1?}
    B -- Yes --> C([Return the list])
    B -- No --> D[Find the middle]
    D --> E[Sort the left half with mergeSort]
    E --> F[Sort the right half with mergeSort]
    F --> G[Merge: repeatedly take the smaller front item of the two halves]
    G --> H([Return the merged list])
```

*Fig.10* Merge sort (sort by name)

```mermaid
flowchart TD
    A([Start]) --> B[Push the range 0 .. n-1 on the stack]
    B --> C{Stack empty?}
    C -- Yes --> Z([End])
    C -- No --> D[Pop a range low .. high]
    D --> E{low at least high?}
    E -- Yes --> C
    E -- No --> F[Choose pivot: median of first, middle, last]
    F --> G[Three-way split: smaller to the left, larger to the right, equal in the middle]
    G --> H[Push the left range and the right range, smaller one last]
    H --> C
```

*Fig.11* Quick sort with a stack (search ranking and name index)

```mermaid
flowchart TD
    A([Start]) --> B[i = 0]
    B --> C{i < n - 1?}
    C -- No --> Z([End])
    C -- Yes --> D[swapped = false, j = 0]
    D --> E{j < n - i - 1?}
    E -- Yes --> F{rating j < rating j + 1?}
    F -- Yes --> G[Swap them, swapped = true]
    F -- No --> H[j = j + 1]
    G --> H
    H --> E
    E -- No --> I{swapped?}
    I -- No --> Z
    I -- Yes --> J[i = i + 1]
    J --> C
```

*Fig.12* Bubble sort (sort by price and by rating)

```mermaid
flowchart TD
    A([Start with text a and name b]) --> B[Make a table of size len a + 1 by len b + 1]
    B --> C[Fill the first row with 0 .. len b and the first column with 0 .. len a]
    C --> D[For every i and j]
    D --> E{a at i-1 equals b at j-1?}
    E -- Yes --> F[cell = the cell diagonally up-left]
    E -- No --> G[cell = 1 + the smallest of up, left, up-left]
    F --> H{More cells?}
    G --> H
    H -- Yes --> D
    H -- No --> I([Return the bottom-right cell])
```

*Fig.13* Levenshtein distance

##### 8.1

![v1-book](./demo/assets/v1-book.png)
*Fig.14* book page in version 1:
- the user chose a zone and the number of tickets.
- the interface did not yet support choosing seats.
---
