# ICT SBA Project, 2027 DSE, 
## Clifford Wu Jia An, St Paul's College

## 0. Prerequisites

### 0.1 Reference files

for example data stored in the database for development and debugging purposes, see `report-reference/report-ref--db-demo-data.pdf`

for a summarized list of all the figures used in this report, see `report-reference/report-ref--figs.pdf`


### 0.2 Reference videos

Demonstration videos are stored in https://www.youtube.com/@Azusalina-14jul29jun-CWu

There are 3 demo videos in total.
Titles of the demo videos feature the contents illustrated in the video.


### 0.3 how to run this project

after unzip, enter the `sba-proj` folder.
run the following command through your system terminal under the `sba-proj` folder :
```bash
cd back-end;
# enter the back-end folder
npm install;
# install the necessary dependencies
node serv.js
# start the server, a local web should be shown in the browser.
```

### 0.4 test account

Account name:`a`  
Password:`Aa714714!`

### 0.5 contents
|  content | Section |
| --- | --- |
| **Task 1** (a) data types and data structures | [2.1](#21-database-erd-graph), [2.2](#22-data-structures) |
| (b) searching and displaying events | [3.2](#32-searchbrowse), [4.1](#41-sort), [4.2](#42-others) |
| (c) booking, seat selection and payment simulation | [3.3](#33-choose-seats), [3.5](#35-payment-and-transaction), [5.5](#55-payment-transaction), [5.6](#56-locking-seats) |
| (d) stepwise refinement: main menu loop and key features | [3.0.0](#300-stepwise-refinement) |
| (e) flowcharts of (d) | Fig.2.1-2.3, Fig.4, Fig.5, Fig.7, Fig.8-13 |
| modular approach, declaration, scope, parameter passing | [2.3](#23-modular-design-scope-and-parameter-passing) |
| reusability and portability | [2.4](#24-about-reusability-and-portability) |
| interface; input and validation | 3.1-3.8; [3.9](#39-input-validations) |
| error handling | [6.1](#61-boundary-and-error-cases), [6.3](#63-error-track) |
| **Task 2** test plan, test data, unit and system tests | [7.0](#70-test-plans)-7.2 |
| debugging | [6.3](#63-error-track), [8.6](#86-debugging) |
| one major change and its improvement | [8.1](#81-major-change-from-zone-tickets-to-a-seat-map)-8.5 |
| pros and cons, algorithm optimisation, evaluation | [8.7](#87-pros-and-cons-of-the-program-design), [8.8](#88-algorithms-optimization), [8.9](#89-evaluation-regarding-the-targets) |


<div style="page-break-after: always;"></div>




## 1. Introduction

### 1.1 Overview
This project is an opera ticket booking system for the *option C booking-system* task following the sba guidelines.  


A user can:
- search for an opera;
- choose his/her seats on a grid seat map;
- pay with a virtual wallet;
- refund the whole order on request  

An administrator can:  
- create gift codes;  
- monitor and manage seat status;  

Note that the payments are simulated; no real payment provider is used, 

Thus every payment is conducted by the user's wallet created automatically when they verify their account after signing up.


The database:(with reference to `/back-end/user.sql`)
- holds 15 operas with two performances each (30 performances in total)
- one seat map of 140 seats(**row** *a*-*j*, **col** *1*-*14*) shared by every performance.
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

*Fig.0*, project structure highlighting each file's role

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
- All emails are sent through the *Mailersend* api;
Note that an `exec` function in `child_process` is used in `serv.js`, so when the server starts, the front-end page will show up in the user's default browser

---

<div style="page-break-after: always;"></div>



## 2. Database design

Powered by PostgreSQL, every request goes through an *Express* server, which keeps all sql queries in one file (with reference to `back-end/queries.js`)

### 2.1 Database ERD graph
![erd](./demo/assets/erd.svg)

<div style="page-break-after: always;"></div>

**All table overview**
| Table(abbr)                   |Primary key   |Foreign key| Constraints|Use 
|:--:                           |:--:          |:--:                 |:--:|:--:|
| user_infor *(u)*              |u.uid         |-| u.id unique, u.email unique| user data|
|  wallet *(w)*                 |w.uid         | w.uid *ref* u.uid |balance>=0 |  user balance|
|gift_code *(gc)*               |gc.code       | gc.claim_by *ref* u.id | gc.amount>0 |gift code|
|email_verification *(ev)*      |ev.token      | ev.userid *ref* u.id |- |signup token|
|pwd_reset *(pr)*               |pr.token      |  -  |- |reset token|
|opera *(op)*                   |op.opera_id   |  - |op.rate<=10.0 |opera data|
|prices *(p)*                   |p.pid         | p.opera_id *ref* op.opera_id| -|store prices|
|lv                             |lv.id         |  - |- |multipliers|
|orders *(or)*                  |or.order_id   | or.uid *ref* u.uid | -|store order details|
|seat *(s)*                     |s.seat_id     |  - | s.zone in designated value|seat data|
|seat_block *(sb)*              |sb.pid,sb.seat_id        | sb.pid *ref* p.pid<br>sb.seat_id *ref* s.seat_id|-|blocked seat&reason|
|ticket *(t)*                   |t.ticket_id   | t.opera_id *ref* op.opera_id<br>t.order_id *ref* or.order_id<br>t.pid *ref* p.pid<br>t.seat_id *ref* s.seat_id;  |one valid ticket per seat and performance (`ux_ticket_live_seat`) |ticket data|
|wallet_transaction *(wt)*      |wt.tx_id      | wt.uid *ref* u.uid<br>wt.order_id *ref* or.order_id |wt.amount>0<br>wt.tx_type in designated value | transac history|

data dicts are given below for the 6 tables that hold the **booking** and **payment data**. The other 7 tables are small, their keys and constraints are in the overview table above, and the full definitions are in `back-end/user.sql`.

<div style="page-break-after: always;"></div>

**Table: `ticket`** 

| Field         | Type      | Size  | Key / constraint      | Example              | Meaning                       |
| :---:           | :---:       | :---:   | :---:                   | :---:                  | :---:                           |
| `ticket_id`   | varchar   |  50   | Primary                   | `TK-<time>-<8 hex>`  | ticket number                 |
| `opera_id`    | int       |   -   | foreign -> `opera`         | 3                    | opera (denormalised)          |
| `order_id`    | int       |   -   | foreign -> `orders`        | 12                   | order it belongs to           |
| `pid`         | int       |   -   | foreign -> `prices`        | 5                    | performance                   |
| `seat_id`     | int       |   -   | foreign -> `seat`          | 17                   | seat                          |
| `seat_class`  | varchar   | 20    |                       | `premium`            | zone at sale (denormalised)   |
| `seat_class2` | varchar   | 20    |                       | `ADULT`              | ticket type (denormalised)    |
| `seat_num`    | int   |   -    |                       | 1                    | order of selection            |
| `unit_price`  | numeric   | 10,2  |                       | 350.00               | price actually paid           |
| `voided_at`   | timestamp |   -    | NULL = valid ticket   | NULL                 | set when refunded             |

<div style="page-break-after: always;"></div>

**Table: `prices`** (one row per performance)

| Field | Type | Size | Key / constraint | Example | Meaning |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `pid` | serial | - | primary | 6 | performance id used inside the system |
| `price_id` | int | - | not null | 42 | plan number shown on the search page ("Plan 42"); with the opera it identifies one performance |
| `opera_id` | int | - | foreign -> `opera` | 1 | opera of this performance |
| `premium` | int | - | | 725 | price of a premium seat |
| `std_high` | int | - | | 439 | price of a std_high seat |
| `std_low` | int | - | | 190 | price of a std_low seat |
| `budget` | int | - | | 114 | price of a budget seat |
| `note` | varchar | 100 | | `aida caseII-006-9d0e1d` | label for the administrator |
| `time` | timestamp | - | | 2009-07-06 15:30:00 | date and time of the performance |

<div style="page-break-after: always;"></div>

**Table: `seat`**

| Field | Type | Size | Key / constraint | Example | Meaning |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `seat_id` | serial | - | primary | 1 | seat number used inside the system |
| `row_label` | char | 1 | not null | `A` | row letter, A-J |
| `col_no` | int | - | not null; unique with `row_label` | 1 | seat number in the row, 1-14 |
| `zone` | varchar | 20 | one of premium, std_high, std_low, budget | `premium` | price zone |
| `is_accessible` | boolean | - | not null, default false | false | wheelchair space |

<div style="page-break-after: always;"></div>

**Table: `orders`**

| Field | Type | Size | Key / constraint | Example | Meaning |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `order_id` | serial | - | primary | 12 | order number |
| `uid` | int | - | foreign -> `user_infor` | 3 | buyer |
| `book_time` | timestamp | - | default now | 2026-11-26 18:00:00 | when the order was made |
| `transac_time` | timestamp | - | | 2026-11-26 18:00:00 | when it was paid |
| `transac_method` | varchar | 50 | | `WALLET_BALANCE` | payment method |
| `sum_fee` | decimal | 10,2 | | 1005.00 | total paid (kept on purpose, 2.1.1) |
| `transac_status` | varchar | 20 | | `COMPLETED` | `COMPLETED` or `REFUNDED` |

<div style="page-break-after: always;"></div>

**Table: `user_infor`**

| Field | Type | Size | Key / constraint | Example | Meaning |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `uid` | serial | - | primary | 3 | user number |
| `id` | varchar | 20 | unique | `opera_fan` | user name |
| `pwd` | varchar | 255 | | 128 hex characters | scrypt hash of the password, never the password |
| `salt` | varchar | 64 | | random text | salt used for the hash |
| `email` | varchar | 50 | unique | `fan@example.com` | e-mail address |
| `birth` | date | - | | 2009-06-29 | birth date |
| `create_at` | timestamp | - | default now | 2026-11-20 10:00:00 | sign-up time |
| `verified` | boolean | - | default false | true | e-mail verified |

<div style="page-break-after: always;"></div>

**Table: `wallet`**

| Field | Type | Size | Key / constraint | Example | Meaning |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `uid` | int | - | primary, foreign -> `user_infor` | 3 | owner (one wallet per user) |
| `balance` | numeric | 12,2 | not null, default 0.00, balance >= 0 | 30.00 | money left |
| `updated_at` | timestamp | - | default now | 2026-11-26 18:00:00 | last change |

<div style="page-break-after: always;"></div>

#### 2.1.1 3nf and deliberate exceptions
most tables are normalized following 3nf
- a price is stored once per performance in `prices`,not in every ticket.
- a seat's row, col and zone are stored once in `seat`

some fields break 3nf on purpose:
- `ticket.opera_id`:
    - can be derived from `ticket.pid`->`prices.opera_id`
    - the reason why it is kept is that the order list shows the opera without need to use a join
- `ticket.seat_class` (zone):
    - can be derived from `ticket.seat_id` -> `seat.zone`
    - the reason why it is kept is that **Settings** shows the ticket breakdown directly
- `ticket.seat_class2` (ticket type):
     - stores the ticket type (`ADULT`, `STUDENT`, `WHEELCHAIR`) as text instead of a foreign key to `lv`;
    - this keeps the name readable for the admin seat monitor, but the database cannot check that the name exists in `lv`, so the server checks it before saving (400 `invalid_seats`, test 5).
- `orders.sum_fee`:
    - can be derived from sum of `ticket.unit_price`.
    - the reason why it is kept is that the total can be shown without adding up tickets

<div style="page-break-after: always;"></div>

note:
1.  `ticket.unit_price` is ***not*** a 3nf violation:
- it records the price at the moment of sale, and a later change in `prices` will not and must not change its value.
2. a refund deletes nothing. it sets `ticket.voided_at`, so the payment history stays and the seat is free again.  
3. (findings from re-evaluation)  `opera.show_time` is left over from early versioins, when every opera had one show time. the real performance times are stored in `prices.time`, and the program no longer reads `opera.show_time`.
4. the table `prices` holds one row per performance (`pid`). The 4 zone prices are columns rather than rows, because every performance always has exactly 4 zones. And it would need a new column if a 5th zone is added.



#### 2.1.2 Quick look up index

- the database itself refuses double booking. A unique index `ux_ticket_live_seat` means that two valid tickets for the same seat of the same performance cannot coexist,even if two requests were received at the same moment.

<div style="page-break-after: always;"></div>


### 2.2 Data structures

Choosing a data structure means asking three questions:
- What operation does the feature need;
- How often they are used;
- Most resource-efficient structure that meets the requirements.

Each structure below is used somewhere in the project and is described in the same order:
- What is it; **(a1)**
- How i built and implemented it; **(a2)**
- Where did i use it; **(a3)**
- Why i chose it; **(a4)**

<div style="page-break-after: always;"></div>


#### 2.2.1 Stack
##### 2.2.1.1 a1-stack
A **stack** is a lifo list (*last-in,first-out*): the item pushed last is popped first.

##### 2.2.1.2 a2-stack
As there does not exist a built-in `stack` data structure in *JavaScript*, I wrote my own `Stack` class in `sort.js`. It keeps its items in an array.
- a counter `top` that always points to the last item(-1 when the stack is empty).
- `push` increases `top` and stores the value,
- `pop` returns the item at `top` and decreases it
- `peek` reads it without removing it,
- `isEmpty` tests whether `top` is below zero($i.e. -1$).
All four operations take a fixed number of steps $O(1)$, because they only touch the end of the list.


##### 2.2.1.3 a3-stack
The stack is used by `quickSortInPlace`, Quick sort splits a list into smaller ranges and must come back to ranges that are not sorted yet.

##### 2.2.1.4 a4-stack
A common way to do this is recursion, but then the browser keeps a hidden call stack that is uncontrollable.  
As an alternative solution, I chose to:
- **push the range** [start,end] on my own stack
- **pop a range**
- **split it**
- **push the two smaller ranges back**.   

Pushing the larger range first means the smaller one is handled first,
so the stack never holds more than about $\log_2{(n)}$ ranges. 

- The Advantage is that the memory use is visible and bounded,  
- The Disadvantage is that the code is longer than the recursive version.  

<div style="page-break-after: always;"></div>


#### 2.2.2 Queue

##### 2.2.2.1 a1-queue
A **Queue** is a fifo list (*first-in,first-out*):  
The item that waited longest leaves first,like a real queue at a box office.

##### 2.2.2.2 a2-queue
My **Queue** class in `ticket-queue.mjs` has:  
`enqueue` (add at the back);  
`dequeue` (remove from the front);  
`isEmpty` and `length`.  
Note that the queue does not store the items itself, it delegates to a linked list.

##### 2.2.2.3 a3-queue  
The queue is used in the payment route.  
After the order and the wallet payment are saved, the chosen seats are put in the queue in the order in which the user chose them.  
The route then repeatedly takes the first seat out, creates a ticket number for it and saves the ticket row.   
As a result, the ticket numbers and the `seat_num` column follow the order of selection,  and the confirmation page lists the tickets in the same order.
##### 2.2.2.4 a4-queue
A plain array would also work, but the queue states the rule ***First chosen,First ticketed*** in the code itself.

<div style="page-break-after: always;"></div>


#### 2.2.3 Linked list
##### 2.2.3.1 a1-linked list
A linked list stores each item in a node that also points to the next node, so items do not have to sit next to each other in memory.
##### 2.2.3.2 a2-linked list
In **JavaScript** I imitate pointers with array indices.  
`LinkedList` class in `ticket-queue.mjs` keeps:  
an array `nodes`;  
a `head` (index of the first node);  
a `tail` (index of the last node);  
a `length`;  

To append, the list takes a free slot or the next new position, writes the node,links the old tail to it and moves `tail`.  
To remove the first item it reads the node at `head`, moves `head` to that node's `next`, and puts the slot in `freeSlots`.
##### 2.2.3.3 a3-linked list
The linked list is used inside the [Queue](#222-queue) class, which the payment route `PaymentOrder` uses to turn the chosen seats into tickets.
##### 2.2.3.4 a4-linked list
Adding at the tail and removing from the head both take only $O(1)$ and never move the other items, while `shift()` on an array moves every remaining item one place to the left, i.e. $O(n)$.  
For at most 8 tickets, the difference cannot be measured, but it is a reason a queue is normally built on a linked list, and the same class would scale to a much larger queue.  
The cost is a longer class and the need to manage `freeSlots` correctly.

<div style="page-break-after: always;"></div>


#### 2.2.4 set
##### 2.2.4.1 a1-set
*A* set is a collection without duplicates that answers "is this item in the set" quickly.  
##### 2.2.4.2 a2 and a3-set (how I built it and where I used it)
The booking page keeps the chosen seats in a collection keyed by seat number(a`Map` from seat number to ticket type), and the admin page keeps the picked seats in a `Set`.When a seat is clicked, the code asks whether the seat number is already there;
if it is, the seat is removed (a second click cancels the choice), otherwise it is added.  
The size of the collection gives the number of chosen seats, which is compared with the limit of 8, and the same collection supplies the list of seats that is sent to the server.
##### 2.2.4.3 a4-set
With an array the code would have to search the whole array on every click and prevent duplicates itself.  
A set makes duplicates impossible by design, and it also matches the rule on the server,which rejects an order that contains the same seat twice.

<div style="page-break-after: always;"></div>


#### 2.2.5 map(hashmap)
##### 2.2.5.1 a1-map
A **hash table** stores items under a key and finds an item by its key in a fixed number of steps on average.
In *JavaScript* a plain object (or a `Map`) is a hash table.
##### 2.2.5.2 a2-map
The database returns one row for every performance, so an opera with two performances appears twice.  
The route creates an empty object `operaMap` and goes through the rows once.  
For each row it checks whether `operaMap[opera_id]` exists;  
If not, it creates the entry with the following data:
- **name**
- **duration** 
- **rating**
- **an empty list of plans**
- **a search id** made by lower_casing the `name` and replacing `spaces` with `-`;  

It pushes the performance into that entry's `plans`.  
At the end, `Object.values` turns the *table* into a *list* with one entry per opera.
##### 2.2.5.3 a3-map
It is used in the route `/updateOperaData`, which feeds the search page.  
##### 2.2.5.4 a4-map
Because each lookup takes one step, the whole job needs one pass over the rows, $O(n)$.  
Without the table the code would have to search the finished list for the opera for every row, which is $O(n^{2})$ in total.
The same idea is used on a smaller scale in `hall.prices[seat.zone]` in the front-end `book.js`, which finds the price of a zone from the zone name.

<div style="page-break-after: always;"></div>


#### 2.2.6 Two-dimensional grid
##### 2.2.6.1 a1-two-dimensional grid
A two-dimensional grid stores items in rows and columns,  
one item is found with two indices, its row and its column (for example `grid[row][col]`).
##### 2.2.6.2 a2-two-dimensional grid
The database stores the seats as a flat list (`seat` table: **row number**, **seat number**,**zone**,**wheelchair flag**)

The browser turns that flat list into a grid by `groupByRow` (`seats.js`):  
a `Map` whose key is the row letter(`A`to `J`) and whose value is an array of the seats of that row, sorted by seat number.
The result is a grid of 10 rows by 14 seats each. `renderSeatGrid` then walks through the grid row by row; for every row it creates a line, writes the row letter and adds one button per seat.
##### 2.2.6.3 a3-two-dimensional grid
A theatre hall is naturally two-dimensional, rows and seats in a row. 
##### 2.2.6.4 a4-two-dimensional grid
Keeping the seats in a flat list in the database is better for storage and queries, where every seat is one row with a key,  
While a grid is better for drawing, building the grid in the browser, once per page load, gives both.  
The same function draws the booking page and the administrator page, so a change in the layout appears in both.
The cost is one extra pass over 140 seats, which is negligible.

<div style="page-break-after: always;"></div>


#### 2.2.7 Sorted array
##### 2.2.7.1 a1-sorted array
A sorted array keeps its items in order of a key (here the lower-cased opera name).  
A sorted array is the prerequisite requirement for a binary search algorithm as the algo is only correct when the data are sorted.
##### 2.2.7.2 a2 and a3-sorted array (how i built it and where i used it)

`OperaSearchIndex` in `search-index.js` keeps two copies of the opera list;  
`items` in the original order and `sorted`, ordered by lower-cased name.   
The sorted copy is built once when the page loads, using the **quick sort** (will be discussed later),  
and the search page then uses it to find an exact name by **binary search** (will be discussed later),  
With 15 operas the difference to a linear scan is tiny,but binary search needs at most about $\log_2{(n)}$ steps (4 steps for 15 items,20 steps for 1 million items).
##### 2.2.7.3 a4-sorted array
Keeping two arrays costs a little more memory and means the index must be rebuilt (`replace`) whenever the opera list changes.  
I accepted that because the opera list is loaded only once per page. The unsorted copy is still needed: the **name contains the text** search uses a linear search through `items`, and the original order is the tie-breaker when two operas get the same ranking score.

<div style="page-break-after: always;"></div>


#### 2.2.8 records,strings and arrays

Most data in the program are records, one thing with several named fields:  
- An opera in the browser is an object`{ id, name, rate, duration, plans }`,
  - where `plans` is an array of performances`{ price_id, budget, time }`;  
- A seat is `{ seat_id, row, col, zone, accessible, state }`;
- A ticket is `{ticketId, level,seatClass2, seat, unitPrice}`;  
And the booking details stored in `localStorage` between pages are **one record that contains an array of seat records**.

On the server, the same shapes are filled from database rows, using one record for one thing keeps related values together, so a function receives 1 argument instead of 6, and the field names improve the code's readability.

Strings carry names, labels such as `A1`, and search text.  
They are compared only after standardized processing (`trim()` and `toLowerCase()`).  
Thus `aida`, `Aida` and `AIDA` are the same opera.  

Plain one-dimensional arrays hold lists of fixed kind:
- 4 zone names (`ZONES`);
- 3 ticket types (`AUDIENCES`);
- 30 performances of an opera list.

constants such as `MAX_SEATS = 8` give a limit one name that every check uses, so it can be changed in a single place.

<div style="page-break-after: always;"></div>

| Constant           | Value    | Declared in      | Used for   |
| ---                | ---       | ---  | ---    |
| `MAX_SEATS`        | 8      | `book.js` and `serv-main.js`    | seat limit (keep both equal) |
| `AUDIENCES`        | adult, student, wheelchair           | `book.js` and `serv-main.js`   | ticket types (keep both equal)   |
| `ZONES`            | premium, std_high, std_low, budget   | `seats.js`    | zone names    |
| `itemsPerPage`     | 3      | `search.js`                     | results per page    |
| `API_BASE_URL`     | `http://127.0.0.1:3000`             | every page script      | where requests go            |
| verification link  | 1 day             | `queries.js`       | `INTERVAL '1 day'`           |
| reset link         | 15 minutes           | `queries.js`   | `INTERVAL '15 minutes'`      |

<div style="page-break-after: always;"></div>

### 2.3 Modular design, scope and parameter passing

**Modules.** The program is split by job, so each file can be changed and tested on its own (see *Fig.0*).

| module (file) | main functions | used by |
| --- | --- | --- |
| `search/sort.js` | `merge_name`, `insertion_time`, `bubble_descending_price`, `bubble_descending_rate`, `selectionDuration`, `quickSortInPlace`, `Stack` | search page, search index |
| `search/search-index.js` | `binarySearch`, `OperaSearchIndex` | search page |
| `search/search.js` | `levenshtein`, `AccordingToSearchBar`, `renderPage` | search page |
| `book/seats.js` | `groupByRow`, `renderSeatGrid`, `seatUnitPrice` | booking page, admin seat page |
| `serv-utils/serv-utils.js` | `hash`, `validatePassword`, id and e-mail helpers | `serv-auth`, `serv-main` |
| `serv-utils/ticket-queue.mjs` | `LinkedList`, `Queue` | `/PaymentOrder` |
| `queries.js` | every SQL statement | `serv-auth`, `serv-main` |

**Declaration and initialisation.** 
A variable is declared with `const` when its value never changes;  
its value can be changed by declaring it using `let`.  
The few that do not are declared early on purpose:  
`let client;` in the payment, redeem, seat-block and e-mail verification routes is declared before `try`, so the `catch` block can still see it and roll back; it gets its value from `pool.connect()` inside `try`. 

`let score;` in `AccordingToSearchBar` gets a value in every branch of the `if ... else` before it is used.

<div style="page-break-after: always;"></div>

**Scope.**
- *Constants* such as `MAX_SEATS` and `AUDIENCES` are declared once at the top of a module and never changed [section 2.2.8](#228-recordsstrings-and-arrays).
- *Page state* shared by several functions of one page is kept at module level.
- *Local variables* exist only inside one function.
- *Data that must survive a page change* (chosen opera, pending seats, order details) is kept in `localStorage`, because module variables are lost when the browser opens a new page.

**Parameter passing.** JavaScript passes numbers and strings by **value**, and arrays and objects by **reference**.
These are examples:  
- `seatUnitPrice(zonePrice, multipliers, audience)` receives two values and one array, and returns a new number without changing anything outside.
- `merge_name(data)` receives the opera array by reference and writes the sorted result back into it, so the caller's list is sorted in place.
- `quickSortInPlace(items, compare, start, end)` also receives a *function*, `compare`, so the same quick sort ranks search scores and builds the sorted name index.
- `renderSeatGrid(container, seats, options = {})` has a default parameter, so the booking page and the admin page call the same function with different options.

<div style="page-break-after: always;"></div>

### 2.4 About reusability and portability
1. reusability
- `renderSeatGrid` draws both the booking page and the admin page;
- `seatUnitPrice` function is called for every chosen seat, so one rule decides every price on the booking page, and the server applies the same rule in `round2`;
- all sql queries are stored in `queries.js`;
- `home-link.js` adds the same link to the seven pages.

2. portability:
-  Since this is a web project, apart from Node.js and PostgreSQL, which are required by the back-end server, it can run on windows,macos, and linux with a modern browser. the `exec` function call in `back-end/serv.js` uses the right command to open the browser on each of the three systems.

- **Limitations**, run from the source code, the program needs `Node.js`, a `PostgreSQL` database, and, for e-mails only, a MailerSend api key (`MAILERSEND_API_KEY`) and an internet connection, [reference to section 0.3, tutorial on how to run this project ](#03-how-to-run-this-project)

<div style="page-break-after: always;"></div>


## 3. Features
### 3.0 Features-overview
The features are described in the order which a user really meets them.  
A visit starts on the home page, goes through search,choosing seats,signing in (the system requests for it only at the moment of ordering),review,payment and confirmation, and ends with the after-sales pages(wallet,refund).  
The admin tools sit beside this path.  
The home page `index.html` is the main menu, every feature starts from it and returns to it, so each visit to the home page is the start of the 'menu loop'


<div style="page-break-after: always;"></div>

#### 3.0.0 Stepwise refinement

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

*Fig.2.0* Stepwise refinement tree (levels 0-3); every step is written out below.

<div style="page-break-after: always;"></div>

**Level 1: main program**
1. Read the login status from `localStorage`.
2. *Main menu loop* (repeat until the user leaves the website):
   - 2.1 Display the home page menu.
   - 2.2 Get the user's choice.
   - 2.3 Run the chosen module:
     - S (search and book)
     - A (authentication)
     - M (manage account, i.e. settings)
     - D (admin tools)
   - 2.4 Return to the home page.

**Level 2: the four modules of step 2.3**

- **S: Search and book**
  - S1: get the text in the search bar (if it is empty, show every opera and skip S3).
  - S2: load the operas and group them into one record each.
  - S3: rank the operas.
  - S4: show 3 operas per page, with paging and sort options.
  - S5: choose an opera and a performance.
  - S6: choose seats.
  - S7: sign in if needed (module A).
  - S8: review and pay.
  - S9: show the confirmation page.

- **A: Authentication**

  - A1: sign up
  - A2: verify the e-mail link
  - A3: sign in
  - A4: reset the password
- **M: Manage account**

  - M1: show the account and orders
  - M2: refund an order
  - M3: redeem a gift code
  - M4: change the e-mail or birth date
- **D: Administrator tools**

  - D1: check the dev password
  - D2: generate a gift code
  - D3: monitor seats
  - D4: block or unblock seats

<div style="page-break-after: always;"></div>

**Level 3: key features**

**S3** Rank operas (Fig.2.2):
- S3.1: find an exact match by `binary search` on the sorted name index.
- S3.2: find partial matches by `linear search`.
- S3.3: take the next opera.
- S3.4: if it is the exact match, score = -2.
- S3.5: otherwise, if it partially matches the search text, score = -1; otherwise the score is its `Levenshtein distance`.
- S3.6: repeat from S3.3 until every opera has a score.
- S3.7: quick sort by score; equal scores keep the original order.

**S6** Choose seats (Fig.2.3):
- S6.1: load the seat map of the chosen performance.
- S6.2: restore the stored seats (if any); display the grid and the total.
- S6.3: get the user's action.
- S6.4: clicking an idle seat selects it; clicking it again cancels it.
- S6.5: refuse a 9th seat.
- S6.6: when a ticket type changes, recalculate every price and the total.
- S6.7: on Confirm, require at least 1 seat; if not signed in, save the seats and go to A3, otherwise save the details and go to S8.

**S8** Review and pay, on the server (Fig.5):
- S8.1: validate: 1-8 different seats, known ticket types.
- S8.2: begin the transaction and lock the chosen seat rows.
- S8.3: refuse booked, blocked or wrong wheelchair seats (roll back).
- S8.4: calculate every price on the server.
- S8.5: lock the wallet row; refuse if the balance is below the total.
- S8.6: save the order, the wallet debit and one ticket per queued seat, then commit the transaction.

<div style="page-break-after: always;"></div>

| Refinement step | Flowchart |
| --- | --- |
| Level 1, steps 1-2.4 (main menu loop) | Fig.2.1 |
| S3 Rank operas, with S4 paging and sorting | Fig.2.2 |
| S6 Choose seats | Fig.2.3 |
| A1-A3 Sign up, verify and sign in (and S7) | Fig.4 |
| S8 Review and pay | Fig.5 |
| M2 Refund an order | Fig.7 |
| Sorting and searching used in S3 and S4 | Fig.8-Fig.13 [chap 4](#4-algorithms-and-flowcharts) |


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
*Fig.2*, user's journey.  
The arrow from 3.4 to 3.3 shows that after signing in , the user returns to the seat page with the chosen seats restored.

<div style="page-break-after: always;"></div>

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
*Fig.2.1* Flowchart of Level 1, steps 1-2.4: the main menu loop ([section 3.0.0](#300-stepwise-refinement))

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>


### 3.1 Home
Give every visitor, regardless the signin status, one place from which all other features are reachable.

1. The home page shows:
- the search box
- a *Sign in/up* link 
- a link to dev page
2. On load, the page reads `isLoggedIn` and `user` from ***localStorage***.  
If user is already signed in, the authentication link changes to the user's account setting space ([section 3.7](#37-settings)) and a *log out* link appears; otherwise it points to the sign-in page ([section 3.4](#34-authentication))
3. Typing a word in the search box and pressing the btn stores the word in ***localStorage*** (`search_content`) and opens the search page ([section 3.2](#32-searchbrowse)), which it reads it and run the search at once.
4. *Log out* removes `isLoggedIn` and `user` from ***localStorage*** and reloads the home page.
5. The dev link asks for a password in a browser prompt (pwd:aaaa) before it opens the admin tool ([section 3.8](#38-admin-tools))
The 7 pages that have no other way back to the main menu:  
- search
- booking
- auth
- settings
- reset password (request)
- set a new password (`resetTrue`)  
- admin toolkit

show a **Home** link in the top-left corner.  
One shared script (`common/home-link.js`) adds it, thus the link looks the same on every page and can be modified in one place.

<div style="page-break-after: always;"></div>

|page|data used|
|:--:|:--:|
|`index.html`,`main/main.js`|**localStorage**:`isLoggedIn`,`user`,`search_content`|

![home](./demo/assets/home.png)


<div style="page-break-after: always;"></div>


### 3.2 Search/Browse
Help a user find an opera quickly.

1. The search page asks the server for all operas and their performances (`post /updateOperaData`,hash table([section 2.2.5](#225-maphashmap)))
2. If the search box is empty, every opera is shown. otherwise each opera gets a score:  
- $-2$ if the name matches exactly as the text,  
- $-1$ if the name contains the text,  
- otherwise the **Levenshtein distance** between the text and the name. the results are ordered by score; equal scores keep the original order([section 4.2.1](#421-fuzzy-search-levenshtein-distance))
3. The user may choose one of five sort orders. each uses a different algorithm([chap.4 algos and flowcharts](#4-algorithms-and-flowcharts))
4. $3$ operas are shown per page. **previous** on the first page and **next** on the last page are disabled.
5. Each opera shows its:
- name 
- budget price (minimum price) 
- rating
- duration 
- show time  
The show time is a **drop-down list** of the performances,  
Choosing another performance changes the shown time and price.
6. Clicking the opera name stores the chosen opera performance and time in `localStorage` and opens the booking page.

<div style="page-break-after: always;"></div>

|Sort option|Algorithm|
|:--:|:--:|
|Name |Merge sort|
|Show time| Insertion sort|
|Price (high to low)|Bubble sort|
|Rating (high to low)|Bubble sort|
|Duration|Selection sort|

|page|route|table|
|:--:|:--:|:--:|
|`search.html`,`search.js`,`sort.js`,`search-index.js`|`post /updateOperaData`|`opera`,`prices`|

![search page main](./demo/assets/search-main.png)

<div style="page-break-after: always;"></div>


### 3.3 Choose seats

The seat map has 140 seats in 10 rows (A–J)  

The user can pick real seats instead of quantities.

1. The booking page reads the chosen opera and performance from `localStorage` and asks the server for the seat map of that performance (`POST /seatMap`): all 140 seats with their zone, the seats already booked, the seats made unavailable, the four zone prices and the ticket-type multipliers.

2. Each seat is a button in one of four states, idle, selected, booked (a valid ticket exists) or unavailable(the admin blocked it). Booked and unavailable seats cannot be clicked. wheelchair spaces are marked.

3. clicking an idle seat selects it; clicking it again cancels the choice.for every selected seat the user chooses a ticket type;adult,student or wheelchair;the wheelchair type is only offered for a wheelchair space.

4. the price of each seat and the total are shown immediately; zone price * ticket-type multiplier,rounded to cents. the user can also refresh the seat map to see seats that were booked meanwhile.

5. at most 8 seats can be selected; the 9th click shows a message.

6. When the user presses Confirm, the page checks that at least one seat is chosen, then checks whether the user is signed.

If not, the page saves the chosen seats and the address of the seat page in `localStorage` and opens the sign-in page; after signing in, the user comes back and the seats are restored.  
If the user is signed in, the chosen seats, the prices and the total are saved in `localStorage`(`details`) and the review page opens

```mermaid
flowchart LR
 I([Idle])--'user clicks'-->S[Selected]
 S--'user clicks again'-->I
 S--"payment succeeds"-->B[Booked]
 B-- 'order refunded'--> I
 I--"admin blocks"-->U[unavailable]
 U--'admin unblocks'-->I
```

*Fig.3* seat states. note that the admin cannot block a booked seat

<div style="page-break-after: always;"></div>

|page|route|table|
|:--:|:--:|:--:|
|`book.html`,`book.js`,`seats.js`|`POST /seatMap`|`seat`,`ticket`,`seat_block`,`prices`,`lv`|

![book-seat-selection](./demo/assets/book-seat-selection.png)

<div style="page-break-after: always;"></div>


### 3.4 Authentication

Only verified users may spend money and passwords must never be stored in plain text.

A visitor may search and choose seats freely and is only sent to the sign-in page when pressing *Confirm* without being signed in.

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

<div style="page-break-after: always;"></div>


1. **Sign up**  
The signup materials must meet all the requirements below:
- The user name must not exist yet.
- pwd: range between 8-64 characters 
- pwd: at least one uppercase letter
- pwd: at least one lowercase letter
- pwd: at least one digit
- pwd: at least one special character

Every broken rule is reported. 

The server creates a random salt, hashes the password with the salt by using `scrypt` and saves the account as not verified.

![auth-signup](./demo/assets/auth-signup-main.png)

<div style="page-break-after: always;"></div>

2. **Verify**  
A verification email contains a link with a random token valid for one day and usable once. opening the link marks the account verified,marks the token used and creates the user's wallet with initial balance $0.00.
![verification email](./demo/assets/signup-verification.png)

<div style="page-break-after: always;"></div>


3. **Sign in**  
The server compares the hash of the typed password with the stored hash. An account that is not verified is refused. On success the browser stores `isLoggedIn` and `user` in `localStorage` and returns to the seat page

![auth-signin](./demo/assets/auth-signin-main.png)

<div style="page-break-after: always;"></div>


4. **Forgotten password**  
The user enters the email address; a reset link with a token valid for 15 minutes is emailed.The new password is checked against the same rules, saved with a new salt, and the token is marked used. A signed-in user reaches the same page from the account page([settings,section 3.7](#37-settings))
![reset pwd email](./demo/assets/reset-pwd.png)

<div style="page-break-after: always;"></div>


**Return to the seats**  
Before opening the sign-in page, the seat page stores `returnTo` (the seat page) and `pendingSeats` (the chosen seats and ticket types). After a successful sign-in,the browser goes back to the seat page only if `returnTo` is exactly the seat page (a fixed list of allowed addresses,so the value cannot send the user somewhere else); otherwise it goes to the home page.The seat page puts the stored seats back, and the normal reload of the seat map removes any seat that was booked or blocked in the meantime.

***Limit*** After sign-in the browser only remembers the user name;the server does not issue a login credential ([chap.6, boundary-error-track](#6-boundary-casetesterror-track))

|page|route|table|
|:--:|:--:|:--:|
|`auth.html`<br/>`auth.js`<br/> `confirm.html`|`POST /auth/signup`<br/>`GET /auth/:token`<br/>`POST /auth/login`|`user_infor`<br/>`email_verification`<br/>`wallet`|
|`reset.html`|`POST /reset`<br/>`GET /reset/:token`<br/>`POST /reset/updatepwd`|`pwd_reset`<br/>`user_infor`|

<div style="page-break-after: always;"></div>


### 3.5 Payment and transaction

Show the user exactly what will be bought, then turn the selected seats into tickets without ever charging for tickets that do not exist.

1. **Review page** (`pay.html`)  
It lists the opera,the show time, every seat with its zone, ticket type and price, and the total price.
*Return* goes back to the booking page;
*Continue* opens the processing page.
If the booking details are missing,the user is sent back to the booking page.

2. **Processing page** (`pay-mediator`)
It shows a rotating "please wait" message and sends the order to the server (`POST /PaymentOrder`):`username`, `opera` ,`performance` and the chosen `seats` with their `ticket types`.
**The total from the browser is not sent as a price to trust.**

3. **The server side** runs the steps of *Fig.5* in one database transaction.

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

![payment page](./demo/assets/payment-page.png)
![pay-mediator 1](./demo/assets/pay-mediator-1.png)
![pay-mediator 2](./demo/assets/pay-mediator-2.png)

<div style="page-break-after: always;"></div>


4. **response to the processing page**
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

|page|route|table|
|:--:|:--:|:--:|
|`pay.html,.js`<br/>`pay-mediator.html,.js`|`POST /PaymentOrder`|`seat`<br/>`ticket`<br/>`prices`<br/>`lv`<br/>`wallet`<br/>`orders`<br/>`wallet_transaction`|

<div style="page-break-after: always;"></div>


### 3.6 Order confirmation

![OrderConfirm page](./demo/assets/OrderConfirm.png)
![OrderConfirm email](./demo/assets/order-confirm.png)

<div style="page-break-after: always;"></div>

**Order Confirm** page gives the user proof of the purchase.

1. The page reads :
- **order number** 
- **total price** 
- **ticket** 
from **localStorage** and shows:
- **order number** 
- **user** 
- **opera**
- **show time** 
- **ticket level**
- **the number of adult/student/wheelchair tickets**
- **the total price paid** 
and one line per ticket:
- **ticket number**
- **seat**
- **zone**
- **ticket type**

2. The user can press *send me a copy* to receive the confirmation email (`POST /SendConfirmationEmail`).
The page reports success or failure of the sending: a failure does not affect the order.

3. *Return to home* goes back to the home page, from which the account page is reached.

|Page|Route|
|:--:|:--:|
|`OrderConfirm.html,.js`|`POST /SendConfirmationEmail`|


<div style="page-break-after: always;"></div>


### 3.7 Settings

Allow a user to see the balance and orders, refund an order and add balance by using a gift code.

1. **Account page** (`settings.html`)  
It shows:  
- user's `username`,`email`.`birth`,`signup date` and `wallet balance` (`POST /settingGetData`)   
- A list of orders that are not refunded, with `date`,`opera`,`ticket breakdown`, `amount` and `status` (`POST /settingsGetOrders`)

2. **Refund** each completed order has a *Refund* button: a refunded order disappears in the order list. The server refunds the **WHOLE ORDER** (ref. to *Fig.7*)

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

![refund email](./demo/assets/refund-email.png)

<div style="page-break-after: always;"></div>


3. **Gift code**  
The user types a code and press *Redeem* (`POST /redeem`).  
The code row is locked, so two users cannot redeem the same code at once, an unknown code gives *invalid*,a used code gives *already redeemed*;otherwise the amount is added to the wallet and the code is marked as used with the user and the time.

4. **Change password**  
The *reset* button next to the password opens the password reset page[section 3.4,authentication](#34-authentication)

5. **Change email and birth date**  
The **update** button next to each opens an input box. the server checks the new value before saving it. 

- An email address must pass the regex validation check: must contain `@` and a dot and have at most 50 characters.
- A birth date must have the form `YYYY-MM-DD`, be a real date (so 30 feb is refused), not be in the future. 
- A wrong value shows the message and changes nothing.
- A valid value is saved and shown at once(`POST /updateEmail`).  the email address is not verified again after a change([section6.2](#62-constraints-and-limitations))



| Page | Route | Table |
| :--: | :--: | :--: |
| `settings.html,.js` | `POST /settingGetData`<br/>`/settingsGetOrders`<br/>`/refundOrder`<br/>`/redeem`<br/>`/updateEmail`<br/>`/updateBirth` | `user_infor`<br/>`wallet`<br/>`orders`<br/>`ticket`<br/>`wallet_transaction`<br/>`gift_code` |

![settings](./demo/assets/settings-show-order-list.png)


<div style="page-break-after: always;"></div>


### 3.8 Admin tools

Allow the administrator create gift codes ,manage and control seats. these tools are beside the normal user's journey, reached from the dev link on the home page, 

1. **Access**  
The dev link asks for a password in a browser prompt(pwd:aaaa); a wrong password shows a refuse message.

2. **Gift Codes** the admin enters a positive amount.
The pages creates a random code in the form of `XXXX-XXXX-XXXX`(digits and capital letters) and sends it to the server (`POST /toolkit/gen_redeem_code`),which saves it.
the code is shown so that it can be copied and given to a user.

3. **Seat monitor**
The admin chooses a performance (`POST /toolkit/sessions`) and sees the seat map with the state of every seat, summary cards(seats, idle, booked, unavailable, occupancy, income, refunded tickets) and a table by zone (`POST /toolkit/seat_status`)
A *highlight* filter dims every seat that is not in the chosen state (all/idle/booked/blocked)
the page automatically refreshes itself every 5 seconds.

4.  **Status of the seat**
The admin selects several seats, optionally enters a reason, and press the button (`POST /toolkit/seat_block`). a seat that is already booked cannot be blocked(status 409),and blocked seats cannot be bought by users (3.3,3.5)

***Limitations***
 
`/toolkit/...` routes are not checked by the server, so the password prompt only stops a casual visitor, see ([section 6.2, constraints and limitations](#62-constraints-and-limitations),point 4)

| Page | Route | Table |
| --- | --- | --- |
| `toolkit.html,.js`<br/>`seats-admin.html,.js` | `POST /toolkit/gen_redeem_code`<br/>`/toolkit/sessions`<br/>`/toolkit/seat_status`<br/>`/toolkit/seat_block` | `gift_code`<br/>`prices`<br/>`seat`<br/> `ticket`<br/>`seat_block`<br/>`orders`<br/>`user_infor` |


<div style="page-break-after: always;"></div>


![generate gift code](./demo/assets/admin-gen-gift-code-eg.png)
![seat monitor](./demo/assets/admin-monitor.png)

<div style="page-break-after: always;"></div>


### 3.9 Input validations

inputs are checked in the browser for the first round, and then the server checks it again, this is due to a request can be sent without the front end page.  

| Input | Rule | Checked in | Response if wrong |
| --- | --- | --- | --- |
| User name (sign-up) | 1-20 characters; not used yet | server `/auth/signup`; database `unique`, `varchar(20)` | 400 with a message (test 18) |
| Password | 8-64 characters; an upper-case letter, a lower-case letter, a digit and a special character | server `validatePassword` | every broken rule is listed |
| E-mail (sign-up, settings) | contains `@` and a dot; at most 50 characters | server; database `unique`, `varchar(50)` | 400 with a message (tests 19, 20) |
| Birth date | `YYYY-MM-DD`, a real date, not in the future | server `/updateBirth` | "please enter a valid value." (test 25) |
| Verification / reset link | token exists, not used, not expired (1 day / 15 minutes) | database query: `expire_time > NOW()`, `used = FALSE` | `?status=invalid` (test 23) |
| Search text | trimmed and lower-cased; empty means "show all" | browser `AccordingToSearchBar` | - |
| Seats in an order | 1-8 different seats; whole numbers that exist | browser (`MAX_SEATS`) and server `/PaymentOrder` | at-most-8 message; 400 `invalid_request` / `invalid_seats` (tests 3, 4, 6) |
| Ticket type | adult, student or wheelchair; wheelchair only on a wheelchair space | browser (option disabled) and server | 400 (tests 5, 7) |
| Seat status | not booked and not blocked | server `seat_lock` with `FOR UPDATE`; database unique index | 409 `seat_taken` / `seat_blocked` (tests 9, 11) |
| Wallet balance | at least the total | server (wallet row locked); database `balance >= 0` | `insufficientBalance` (tests 2, 13) |
| Gift code (redeem) | exists and not used | server `/redeem` (code row locked) | invalid / already redeemed (test 17) |
| Gift code (admin) | format `XXXX-XXXX-XXXX`; amount above 0 and at most 10000 | browser and server `/toolkit/gen_redeem_code` | 400 `invalid_code_or_value` |
| Block a seat (admin) | the seat is not booked | server `/toolkit/seat_block` | 409 `seat_booked` (test 10) |


<div style="page-break-after: always;"></div>

## 4. Algorithms and flowcharts
### 4.0 reference data
reference data from the database:
| Opera | Rating | Duration (min) |
| --- | --- | --- |
| The Marriage of Figaro | `9.2` | `180` |
| Don Giovanni | `8.9` | `165` |
| The Barber of Seville | `8.7` | `160` |
| La Boheme | `9.5` | `140` |
| Tosca | `9.0` | `130` |



### 4.1 sort

|sorting algorithm|best case|worst case|average|stability|extra space|
|:--:|:--:|:--:|:--:|:--:|:--:|
|selection| $O(n^{2})$ | $O(n^{2})$|$O(n^{2})$|no|$O(1)$|
|insertion| $O(n)$       |$O(n^2)$|$O(n^2)$|yes|$O(1)$|
|merge|     $O(n \log{n})$|$O(n\log{n})$|$O(n\log{n})$|yes|$O(n)$|
|quick|     $O(n \log{n})$   |$O(n^{2})$(rare)|$O(n\log{n})$|no|$O(\log{n})$ (stack)|
|bubble|    $O(n)$       |$O(n^2)$|$O(n^2)$|yes|$O(1)$

<div style="page-break-after: always;"></div>


#### 4.1.1 selection sort

It is used for duration, shortest first. it repeatedly finds the smallest item in the unsorted part and swaps it to the front.  
One of its advantages is that it makes at most $(n-1)$ swaps, which is considered efficient,  
while one of its disadvantages is that it is not stable.  
Several operas in my data share the same duration (150 minutes),so their order after sorting may differ from the original order.

*Trace (durations 180, 165, 160, 140, 130):*
| i | Position of the smallest | List after the pass |
| --- | --- | --- |
| 0 | 4 (130) | `130`, `165`, `160`, `140`, `180` |
| 1 | 3 (140) | `130`, `140`, `160`, `165`, `180` |
| 2 | 2 (160) | no swap |
| 3 | 3 (165) | no swap |

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

#### 4.1.2 Insertion sort
It is used for sort by show time, earliest first.

Each new item is inserted into the already sorted part on its left, so it's highly effective when the list is nearly sorted,while being stable.

*Trace (day of the month of four performances: 25, 12, 29, 20)*:
| Key | List after inserting it |
| --- | --- |
| 12 | 12, 25, 29, 20 |
| 29 | 12, 25, 29, 20 (nothing moves) |
| 20 | 12, 20, 25, 29 |

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>

#### 4.1.3 Merge sort

This is used for sort by name, alphabetically from ***a*** to ***z***, ignoring upper or lower case.

The list is cut in half, each half is sorted by recursion, and the two sorted halves are merged back. it always takes $O(n\log{(n)})$ time but needs $O(n)$ extra space.

*Trace (five names):* 
- **split** into { The Marriage of Figaro, Don Giovanni } and { The Barber of Seville, La Boheme, Tosca };
- **split again** until each part has one name;  
- **merge back**: **D**on Giovanni, **L**a Boheme, **T**he Barber of Seville, **T**he Marriage of Figaro, **T**osca. 

<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>


#### 4.1.4 Quick sort

It is used for ranking the search results and building the sorted name index.  

The algorithm uses a **Stack** instead of recursion.
This is how it works:  

1. **picks a pivot** as the median of the first, middle and last item,  
2. **splits the range** into "smaller/equal/larger than the pivot",
3. **pushes the two outer ranges on the stack**.the smaller one is processed first , so the stack stays short.

*Trace of the first pass (list 5, 3, 8, 1, 9, 2, 7; first = 5, middle = 1, last = 7, so the pivot is 5):*

| Step | Action | List |
| --- | --- | --- |
| 1 | 3 < 5: swap with the first free place | 3, 5, 8, 1, 9, 2, 7 |
| 2 | 8 > 5: swap with the last unchecked item | 3, 5, 7, 1, 9, 2, 8 |
| 3 | 7 > 5: swap with the last unchecked item | 3, 5, 2, 1, 9, 7, 8 |
| 4 | 2 < 5: swap with the first free place | 3, 2, 5, 1, 9, 7, 8 |
| 5 | 1 < 5: swap with the first free place | 3, 2, 1, 5, 9, 7, 8 |
| 6 | 9 > 5: swap with the last unchecked item, stop | left `[3, 2, 1]`, pivot 5, right `[9, 7, 8]` |

<div style="page-break-after: always;"></div>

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


<div style="page-break-after: always;"></div>


#### 4.1.5 Bubble sort

This one is used both for sort by price and by rating.

Neighbouring items are compared and swapped when they are in the wrong order, so the smallest item sinks to the end in every pass. if a whole pass has no swap, the list is sorted and the algorithm stops early.

*Trace (ratings 9.2, 8.9, 8.7, 9.5, 9.0):*

| Pass | List after the pass | Swap? |
| --- | --- | --- |
| 1 | 9.2, 8.9, 9.5, 9.0, 8.7 | yes |
| 2 | 9.2, 9.5, 9.0, 8.9, 8.7 | yes |
| 3 | 9.5, 9.2, 9.0, 8.9, 8.7 | yes |
| 4 | 9.5, 9.2, 9.0, 8.9, 8.7 | no, stop |


<div style="page-break-after: always;"></div>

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

<div style="page-break-after: always;"></div>


### 4.2 Others

#### 4.2.1 fuzzy search: levenshtein distance


The levenshtein distance is the smallest number of insertions/deletions/substitutions that turns one string into another.
A user who types `ada` still finds `aida`, because the distance between the two words is $1$:

The time and space needed for this algorithm(l.distance) are $O(m \times n)$ for strings of length $m$ and $n$, which is small for opera names.

In **ranking** (S3, *Fig.2.2*), the distance is used only when the text is neither equal to a name (score $-2$) nor part of a name (score $-1$). All scores are then sorted with quick sort, and the original position breaks ties, so the ranking is stable.

Some opera names in the database are short lowercase codes (e.g. `aida` and `carmen`), and some are full titles(e.g.`The Marriage of Figaro.`).The text and names are converted to lowercase and trimmed before comparing, so both kinds are found.

|/ | (empty) | a | i | d | a |
| --- | --- | --- | --- | --- | --- |
| (empty) | 0 | 1 | 2 | 3 | 4 |
| a | 1 | 0 | 1 | 2 | 3 |
| d | 2 | 1 | 1 | 1 | 2 |
| a | 3 | 2 | 2 | 2 | **1** |


<div style="page-break-after: always;"></div>

```mermaid
flowchart TD
    A([Start with text a and name b]) --> B[Make a table of size of length of a +1 by length of b + 1]
    B --> C[Fill the first row with 0 to length of b and the first column with 0 to length of a]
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

<div style="page-break-after: always;"></div>


#### 4.2.2 Linear search& Binary search

`OperaSearchIndex` keeps a copy of the operas sorted by name (using [quick sort](#414-quick-sort)).  
An exact name is found by binary search: start by looking at the middle item, then continue in the half where the name can be, so each step removes half of the items. 
It needs $O(\log{(n)})$ steps.
while the linear search used for **part of a name** needs $O(n)$ steps.


<div style="page-break-after: always;"></div>


## 5. implementation

This chapter includes short extracts from the source files.  
Each section implements a step in chap.3 or a box of a flowchart in [chap.4](#4-algorithms-and-flowcharts).

### 5.1 Seat grid

This part groups seats by row,  
with reference to `front-end/book/seats.js`.  
featuring [#3.3 choose seats](#33-choose-seats) 

```js
export function groupByRow(seats) {
    const rows = new Map();
    for (const seat of seats) {
        if (!rows.has(seat.row)) rows.set(seat.row, []);
        rows.get(seat.row).push(seat);
    }
    for (const list of rows.values()) list.sort((a, b) => a.col - b.col);
    return rows;
}
```

`groupByRow` turns the flat list of seats into the grid described in [section 2.2.6, two dimensional grid](#226-two-dimensional-grid)

The resulting seat map is shown in [section 3.3, choose seats](#33-choose-seats).
<div style="page-break-after: always;"></div>


### 5.2 Seat price

With reference to `front-end/book/seats.js`  
Featuring [#3.3 choose seats](#33-choose-seats) and price step of *Fig.5*  
```js
export function seatUnitPrice(zonePrice, multipliers, audience) {
    const found = multipliers.find(m => m.name === audience);
    const multiplier = found ? Number(found.multiplier) : 1;
    return Math.round(Number(zonePrice) * multiplier * 100) / 100;
}
```
note that the multiplier comes from table `lv`,an unknown type falls back to `1`.
multiplying by 100 before `Math.round()` and dividing afterwards rounds to nearest cents,
and the server uses the same rule in its own function `round2`, so the page and the server show the same total.

![book-price-calculate](./demo/assets/book-price-calculate.png)

<div style="page-break-after: always;"></div>


### 5.3 levenshtein distance

Featuring [# 4.2.1 fuzzy-search, levenshtein-distance](#421-fuzzy-search-levenshtein-distance).  
Note that `arr` is the table shown in the trace of [section 4.2.1](#421-fuzzy-search-levenshtein-distance).  
with reference to `front-end/search/search.js`.
```js
function levenshtein(searchInput, data) {
    const a = searchInput.length;
    const b = data.length;
    const arr = [];
    for (let i = 0; i <= a; i++) {
        arr[i] = [];
    }
    for (let i = 0; i <= a; i++) {
        arr[i][0] = i;
    }
    for (let j = 0; j <= b; j++) {
        arr[0][j] = j;
    }
    for (let i = 1; i <= a; i++) {
        for (let j = 1; j <= b; j++) {
            if (searchInput[i - 1] === data[j - 1]) {
                arr[i][j] = arr[i - 1][j - 1];//inherit last result in previous diagonal block if no change is made
            } else {
                arr[i][j] = Math.min(
                    arr[i - 1][j] + 1,    // Del
                    arr[i][j - 1] + 1,    // Insert
                    arr[i - 1][j - 1] + 1 // Sub
                );
            }
        }
    }
    const result = arr[a][b];
    return result;
}
```

Equal letters copy the diagonal value, otherwise the smallest of (`deletion`/`insertion`/`substitution`) +1 is taken.

![levenshtein](./demo/assets/levenshtein.png)


<div style="page-break-after: always;"></div>


### 5.4 Merge sort

Featuring [# 4.1.3, merge-sort](#413-merge-sort)  
With reference to `front-end/search/sort.js`  

```js
export function merge_name(data = []) {
    if (data.length <= 1) {
        return data;
    }

    const middle = Math.floor(data.length / 2);
    const left = merge_name(data.slice(0, middle));
    const right = merge_name(data.slice(middle));
    const merged = mergeHalves(
        left,
        right,
        (a, b) =>
            String(a.name ?? a.id).localeCompare(
                String(b.name ?? b.id),
                undefined,
                { sensitivity: 'base' }
            )
    );

    for (let i = 0; i < merged.length; i++) {
        data[i] = merged[i];
    }

    return data;
}
```

It is worth noting that this function(`merge_name()`) calls itself on both halves, which uses **recursion**,  
and `localeCompare` with `sensitivity:'base'` ignores upper and lower case.

<div style="page-break-after: always;"></div>


### 5.5 Payment transaction

Features *Fig.5*.  
With reference to `back-end/serv-main/serv-main.js`, extracted from route `/PaymentOrder`.  


```js
client = await pool.connect();
await client.query('begin');
// lock the chosen seats, then check taken / blocked (5.6)
const locked = (await client.query(mainsql.seat_lock, [ids])).rows;
// ... price of every seat: zone price x multiplier, rounded with round2
const payAmount = round2(items.reduce((sum, item) => sum + item.unit, 0));

const userRes = await client.query(mainsql.pay_fetchUser, [user]); // locks the wallet row
const { uid, balance } = userRes.rows[0];
if (parseFloat(balance) < payAmount) {
    await client.query('rollback');
    return res.json({ msg: 'insufficientBalance' });
}
const orderRes = await client.query(mainsql.pay_record_order, [uid, payAmount]);
const walletRes = await client.query(mainsql.pay_updateWallet, [payAmount, uid]);
await client.query(mainsql.pay_record_tx, [txId, uid, newOrderId, payAmount, newWalletBal, description]);

const ticketQueue = new Queue();                       // 2.2.2
items.forEach(item => ticketQueue.enqueue(item));
while (!ticketQueue.isEmpty()) {
    const item = ticketQueue.dequeue();
    await client.query(mainsql.pay_record_seatTicket, [/* one ticket per seat */]);
}
await client.query('commit');
// catch: rollback; finally: client.release(), which returns the client back to the pool for future borrowing
```

<div style="page-break-after: always;"></div>

It is worth noting that all transaction-related statements use the same database connection `client`, which is essential here, because a transaction only works if `begin`, and changes and `commit` or `rollback` go through one connection.
The wallet row is locked by `pay_fetchUser`(FOR UPDATE OF w), so two payments from one wallet cannot both pass the balance check (section [8.6](#86-debugging))
Any step fails would lead to a `rollback` action which undoes everything.



For screenshots of the review, processing and confirmation pages, with reference to [section 3.5 payment&transaction](#35-payment-and-transaction) and [section 3.6 order-confirmation](#36-order-confirmation)

<div style="page-break-after: always;"></div>


### 5.6 Locking seats 

Featuring *Fig.5*  
With reference to `back-end/queries.js` and `back-end/user.sql`  

```js
const seat_lock = `select seat_id, row_label, col_no, zone, is_accessible from seat where seat_id = any($1::int[]) order by seat_id for update`
```

`for update` at the end of the query makes a second payment for any of the same seats wait until the first one finishes.

```sql
create unique index if not exists ux_ticket_live_seat on ticket(pid,seat_id) where voided_at is null;
```

and the unique index refuses a second valid ticket even if something slips through.

![admin-lock](./demo/assets/admin-ref-lock-seat.png)
![user-lock](./demo/assets/user-proof-block-seat.png)

### 5.7 Seat monitor counting

Featuring [3.8 admin tools](#38-admin-tools)  
With reference to `back-end/serv-main/serv-main.js`, route `/toolkit/seat_status`  


![reference](./demo/assets/non-null-monitor.png)


```js
rows.forEach(row => {
            summary[row.state] += 1;
            if (row.state === 'booked') summary.revenue += Number(row.unit_price);
            if (!summary.byZone[row.zone]) summary.byZone[row.zone] = { idle: 0, booked: 0, blocked: 0 };
            summary.byZone[row.zone][row.state] += 1;
        });

```

One pass over the 140 rows fills the totals and the table by zone.  
`unit_price` is converted by `Number()` because PostgreSQL returns a `numeric` value as text.


<div style="page-break-after: always;"></div>

### 5.8 Password hashing

Features [#3.4, authentication](#34-authentication)  
With reference to `back-end/serv-utils/serv-utils.js`  
```js
export function hash(pwd, salt) {
    return new Promise((resolve, reject) => {
        if (typeof pwd !== 'string' || typeof salt !== 'string') {
            reject(new TypeError('Password and salt must be strings.'));
            return;
        }

        crypto.scrypt(pwd, salt, 64, (error, derivedKey) => {
            if (error) {
                reject(error);
                return;
            }

            resolve(derivedKey.toString('hex'));
        });
    });
}
```
Note that only salt and this hash are stored in the database, so a stolen database does not contain any passwords.

reference records in the table:
![sample database records](./demo/assets/db-example-user-hash.png)

<div style="page-break-after: always;"></div>



## 6. boundary case,test,error track

### 6.1 Boundary and error cases

Validation rules, with the response to invalid inputs, are listed in [section 3.9, input-validations](#39-input-validations),  
Boundary and invalid cases are tested in [chap.7:tests](#7-tests)


<div style="page-break-after: always;"></div>

### 6.2 constraints and limitations
1. Seats are not held: if two users pay at the same moment, the slower one is told on the processing page, after pressing *Continue*,  that the seat he/she chose was taken.  
It is accepted because a hold would need timers and release rules which this project does not strictly require.
2. A refund covers a whole order, not one ticket.
3. The server does not issue a login token/credential.
    - Every route received only the username for identification purposes, thus anyone who knows a user name can call these payment-related routes for that user.
    - such a person could read the user's email, birth date and wallet balance, or change the e-mail address and then reset the pwd to take over the account
    - therefore the system only meets the needs od a demonstration, which is sufficient enough here.
    - it was discovered late in development, adding it would mean changeing every route, thus it is not implemented.
4. The admin tools are implemented at the late-stage of the developing cycle and used as a tool for debug and demonstration, thus it is only protected by a password prompt in the browser, while the `/toolkit/..` routes didn't implement a server-side check.
As a consequence, anyone who can reach the server can create a redeem code and redeem it. ([section 3.8, administrator tools](#38-admin-tools))

5. A new email address is saved without a new verification email ([section 3.7, settings](#37-settings))

6. The seats are remembered across the sign-in only in the same browser, and only for one return to the seat page ([section3.4](#34-authentication)).
7. Payment is simulated with a wallet.
8. note that all 30 performances in the sample data are in 2009 which are fabricated.
- The server does not strictly compare the performance time with the system time(current time),
- Thus a performance that has already finished can still be booked/refunded
- note that a real system would reject such requests(book/refund an already-finished performance)
9. If the verification email cannot be sent, and the account has already been created, the user cannot sign up again with the same name, and there is no *resend* button.

<div style="page-break-after: always;"></div>


### 6.3 Error track

All errors are tracked and logged with `console.log` or `console.error` in the server terminal.  
Failed database steps are rolled back and answered with an HTTP status:
- 400, invalid input;
- 409, conflict
and a brief message.


Errors recorded below were found and fixed during testing.

| ID | What the user saw | Cause (file) | Fix | Result of the re-test |
| --- | --- | --- | --- | --- |
| 1 | Changing the e-mail or the birth date showed "server not reachable", although the database had changed | `settings.js` read the variable `result`, which does not exist (the response was named `res`) | `res[key]` | The new value is shown at once, with no warning |
| 2 | A seat chosen on one opera appeared again on a different opera | `book.js` read `pendingSeats` with `getItem` but never removed it | `removeItem` | The saved seats come back once; a second visit starts with an empty selection |
| 3 | After paying, the Back button showed "a seat was just taken, you were not charged" although the money had been taken | `pay-mediator.js` sent the order again each time the page loaded | see [section 8.6](#86-debugging) | test 14 |
| 4 | Two payments from one wallet at the same moment: the second one showed a generic error | `pay_fetchUser` read the balance without locking the wallet row | see [section 8.6](#86-debugging) | test 13 |
| 5 | The confirmation page stayed on "Loading..." when no order was stored | `OrderConfirm.js` read the stored order without checking that it existed | Go back to the home page when it is missing | Opening the page with an empty `localStorage` goes to the home page |
| 6 | After signing out, the previous order and tickets were still stored in the browser | The sign-out removed only two stored items | One list of every stored item is cleared | After sign-out `localStorage` holds no user data |
| 7 | Signing up with a 21-character name or a 60-character e-mail gave "sth error?" (HTTP 500) | The database refused the long value and the route did not check first | Check type, length and format before the database is used; answer 400 | Each case now gives 400 with a clear message |
| 8 | A transaction id contained spaces, such as `tx-20261125 -185924  -0HRGZA ` | The id was built from template pieces that included spaces | One template without spaces and a random part from `crypto.randomBytes` | `tx-20261126-180000-E983EA` (25 characters) |
| 9 | A user who had not verified the e-mail saw "pwd incorrect" | The login page replaced every failure with the same text | Show "please verify your email first" when that is the reason; otherwise the neutral text | Each case shows the right message |
| 10 | Pressing the arrow keys inside the search box turned the page; after a new search the page number was out of date | The key handler ignored where the key was pressed; the page label was not updated by `renderPage` | Ignore the keys when an input has the focus; update the label in `renderPage` | Typing works; the label shows page 1 after a new search |

<div style="page-break-after: always;"></div>


## 7. Tests

### 7.0 test plans

following tests are adopted:
- ***unit test***: check one function with fixed data
- ***system test***: check a route from the browser or with a request:
    - a normal request;
    - a boundary request;
    - an invalid input

### 7.1 Unit tests

Each function was called with fixed data, without the rest of the program. Front-end modules were loaded in the browser console of the running site; back-end modules were run with Node.js.

`lv` below is the multiplier table: adult 1.0, student 0.5, wheelchair 0.8.

| ID | Function | Input | Expected | Actual | Pass |
| --- | --- | --- | --- | --- | --- |
| 1 | `levenshtein` | `'ada'`, `'aida'` | 1 | as expected | True |
| 2 | `levenshtein` | `'tosca'`, `'tosca'` | 0 | as expected | True |
| 3 | `levenshtein` | `''`, `'aida'` | 4 | as expected | True |
| 4 | `seatUnitPrice` | 670, `lv`, `'student'` | 335 |  as expected | True |
| 5 | `seatUnitPrice` | 439, `lv`, `'wheelchair'` | 351.2 |  as expected | True |
| 6 | `seatUnitPrice` | 670, `lv`, `'vip'` (unknown type) | 670 (multiplier falls back to 1) |  as expected | True |
| 7 | `selectionDuration` | durations 180, 165, 160, 140, 130 | 130, 140, 160, 165, 180 |  as expected | True |
| 8 | `insertion_time` | show days 25, 12, 29, 20 | 12, 20, 25, 29 |  as expected | True |
| 9 | `merge_name` | `tosca`, `Aida`, `carmen` | `Aida`, `carmen`, `tosca` (case ignored) |  as expected | True |
| 10 | `bubble_descending_rate` | 9.2, 8.9, 8.7, 9.5, 9.0 | 9.5, 9.2, 9.0, 8.9, 8.7 |  as expected | True |
| 11 | `quickSortInPlace` | 5, 3, 8, 1, 9, 2, 7 | 1, 2, 3, 5, 7, 8, 9 |  as expected | True |
| 12 | `binarySearch` | sorted `aida`, `carmen`, `tosca`; target `carmen`, then `turandot` | 1, then -1 |  as expected | True |
| 13 | `Queue` | enqueue A, B, C; dequeue three times | A, B, C; then `isEmpty()` is true |  as expected | True |
| 14 | `LinkedList` | append A, B; `removeFirst()`; append C | C reuses the freed slot: `nodes.length` stays 2 |  as expected | True |
| 15 | `validatePassword` | `'abc'` | 4 messages: 8-64 characters, upper-case, digit, special character |  as expected | True |
| 16 | `validatePassword` | `'Opera#2027'` | empty list (valid) |  as expected | True |

### 7.2 System tests

| ID | Area | Type | Input | Expected | Actual | Pass |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Payment | Normal | 4 different seats, enough balance | 200 `success`, 4 tickets, wallet reduced by the total | As expected | True |
| 2 | Payment | Boundary | Wallet equal to the total | Accepted, balance 0.00 | Balance 0.00 | True |   
| 3 | Payment | Boundary | 9 seats in one order | 400 `invalid_request` | 400 `invalid_request` | True |
| 4 | Payment | Invalid | The same seat twice | 400 `invalid_seats` | 400 `invalid_seats` | True |
| 5 | Payment | Invalid | Ticket type that does not exist | 400 `invalid_seats` | 400 `invalid_seats` | True |
| 6 | Payment | Invalid | Seat number `1.5` and `9999` | 400 `invalid_seats` | 400 `invalid_seats` | True |
| 7 | Payment | Invalid | Wheelchair ticket on an ordinary seat | 400 | 400 | True |
| 8 | Payment | Invalid | Total changed in the browser | The server price is used | Server price used | True |
| 9 | Seats | Boundary | Two users pay for the same seat at the same moment | One 200, one 409 `seat_taken`, one charge | One 200, one 409 | True |
| 10 | Seats | Invalid | Admin blocks a booked seat | 409 `seat_booked` | 409 `seat_booked` | True |
| 11 | Seats | Invalid | Pay for a seat the administrator has blocked | 409 `seat_blocked` | 409 `seat_blocked` | True |
| 12 | Seats | Normal | Open the seat map of each of the 15 operas | Seat map with 140 seats each | All 15 returned a seat map | True |
| 13 | Wallet | Boundary | Wallet 700, two payments of 670 at the same moment | One `success`, one `insufficientBalance` | `insufficientBalance` and `success`, balance 30.00 | True |
| 14 | Payment | Normal | Press Back on the confirmation page after paying | Confirmation page; no second order | Confirmation page; one order | True |
| 15 | Refund | Normal | Refund a completed order | Wallet increased, tickets voided, seats idle | As expected | True |
| 16 | Refund | Boundary | Refund the same order twice at the same moment | One `success`, one `not_refundable` | `success` and `not_refundable` | True |
| 17 | Gift code | Invalid | Redeem the same code twice | `already redeemed` | `already redeemed` | True |
| 18 | Sign-up | Invalid | User name with 21 characters | 400 with a message | 400 | True |
| 19 | Sign-up | Invalid | E-mail with 60 characters | 400 with a message | 400 | True |
| 20 | Sign-up | Invalid | E-mail `abc` | 400 with a message | 400 | True |
| 21 | Sign-in | Invalid | Correct password, e-mail not verified | "please verify your email first" | The same text | True |
| 22 | Sign-in | Invalid | Unknown user name | "username or pwd incorrect" | The same text | True |
| 23 | Sign-up | Invalid | Use a verification link twice | The second time `?status=invalid` | `?status=invalid` | True |
| 24 | Settings | Normal | Change the e-mail and the birth date | The new values are shown at once | Shown at once, no warning | True |
| 25 | Settings | Invalid | Birth date `2009-02-30` | "please enter a valid value." | The same text | True |
| 26 | Sign-out | Normal | Sign out, then open the confirm page | `localStorage` empty; page goes to home | As expected | True |
| 27 | Search | Normal | Press left arrow inside the search box | The cursor moves; the page does not turn | The page did not turn | True |
| 28 | Payment | Normal | Check a transaction id after a payment | 25 characters, no spaces | `tx-20261126-180000-E983EA` | True |
| 29 | Search | Normal | Search `tosca` | Tosca first (exact match, score -2) | tosca | True |
| 30 | Search | Normal | Search `ada` | Madama Butterfly first (name contains "ada", -1), Aida second (distance 1) | Madama Butterfly, then aida | True |
| 31 | Search | Boundary | Search `tosac` (two letters swapped) | Tosca first (distance 2) | tosca | True |
| 32 | Search | Boundary | Empty search box | All 15 operas in the original order |  as expected | True |
| 33 | Paging | Boundary | Pages 1 and 5 of the 15 results | *Previous* disabled on page 1, *Next* disabled on page 5 |  as expected | True |
| 34 | Sort | Normal | Sort by duration | Tosca (130) first, The Ring of the Nibelung (300) last | sorted result | True |
| 35 | Sort | Normal | Sort by rating | The Ring of the Nibelung (9.6) first, aida (5.0) last | sorted result | True |
| 36 | Reset | Invalid | Use a reset link after 15 minutes | Refused; the password does not change | refused | True |
| 37 | Gift code | Normal | Admin creates a code worth 100; a user redeems it | Wallet +100.00; the code is marked used |  as expected | True |
| 38 | Admin | Normal | Block 2 seats, then open the booking page | Both seats are unavailable and cannot be clicked |  as expected | True |


<div style="page-break-after: always;"></div>


## 8. Task 2: Testing and evaluation

### 8.1 major change: from zone tickets to a seat map

In version 1, the user could choose one zone(budget, std_low, std_high, premium), and set the number of adult, student and wheelchair tickets with **+1** and **-1** buttons. no seat was chosen.

<div style="page-break-after: always;"></div>

![v1-book](./demo/assets/v1-book.png)
*Fig.14* book page in version 1:
- the user chose a zone and the number of tickets.
- the interface did not yet support choosing seats.

<div style="page-break-after: always;"></div>

```js
//extracted from early developed version 1, serv-main.js, route /PaymentOrder
const { user, opera, level, sum_price, adult, student, wheelchair } = req.body;
const payAmount = parseFloat(sum_price);   // the total sent by the browser is charged without verify by the backend server itself
await pool.query('BEGIN');                  // each pool.query may use a different connection
// one ticket per +1, with seat_num with only simpler counter 1,2,3 etc..
```

<div style="page-break-after: always;"></div>


### 8.2 problems of version 1


| # | Problem | Cause |
| --- | --- | --- |
| 1 | A user could pay any amount by changing the total | The server charged `sum_price` from the browser |
| 2 | More tickets than seats could be sold, and two users could both hold "seat 1" | No seat table and no limit; `seat_num` only counted inside one order |
| 3 | A ticket did not say where to sit | A ticket stored only the zone |
| 4 | Wheelchair tickets could be bought in any zone, in any number | The data had no wheelchair spaces |
| 5 | A failure in the middle could leave half an order | `BEGIN`, the inserts and `COMMIT` were executed without using one client taken from the pg pool|


<div style="page-break-after: always;"></div>


### 8.3 fixes and innovations


- **Data**  
introduce two new sql tables here:
1. `seat` holds 140 seats in rows *A* to *J* with 14 seats per row:
    - premium A-B, std_high C-E, std_low F-H, budget I-J, and 2 spaces for wheelchair.
2. `seat_block` holds the seats already blocked by the admin.
    - Each ticket now stores:
       -  `pid`, 
       - `seat_id`, 
       - `unit_price`. 
       - `voided_at`
    - together with the *unique* index `ux_ticket_live_seat` ,which allows only one valid ticket for a seat of a performance , see [section 2.1.2 quick lookup index](#212-quick-look-up-index)
- **Interface**
    - a visual seat map is added (see [section 5.1 seat grid](#51-seat-grid), *Fig.3*), at most 8 seats, one ticket type for each seat.
- **Server**
    - The browser sends only the seats and the ticket types, and during the payment transaction, the server locks the chosen seat rows until it either *commits* or *rolls back* (see [section 5.6, locking seats](#56-locking-seats)), and also checks for seat status(taken/blocked/wheelchair seats).
    - The server calculates every price itself(see [section 5.2, seat price](#52-seat-price)) and saves all data in one transaction on one connection (see [section 5.5, payment transactions](#55-payment-transaction), *Fig.5*)
- **Admin**
    - blocking seats and monitoring seat/performance data(see [section 3.8, admin tools](#38-admin-tools)) became possible since every seat now exists in the database.

```js
// v1
const payAmount = parseFloat(sum_price);
// v2
const payAmount = round2(items.reduce((sum, item) => sum + item.unit, 0));
```

<div style="page-break-after: always;"></div>


### 8.4 Improvements

| Problem (version 1: section 8.2) | Version 2 | Evidence |
| --- | --- | --- |
| Problem.1 price | The server price is charged | test 8 |
| Problem.2 overselling | The second payment for a seat gets 409 `seat_taken` and is not charged | test 9 |
| Problem.3 no seat on the ticket | Every ticket shows its seat | test 1; e-mail in [section 3.6, order confirmation](#36-order-confirmation) |
| Problem.4 wheelchair | 400 on an ordinary seat | test 7 |
| Problem.5 half orders | One connection; any failure rolls back | test 9, test 11 |

Changes made above also introduce new tests that version 1 could not have, test.3,4,6,10,11 and 12.

<div style="page-break-after: always;"></div>


### 8.5 cost of the change

1. `book.js` and the route `/PaymentOrder` were rewritten.
2. A payment now needs more queries (lock,checks and prices), which remains efficient for at most 8 seats.
3. Seats are not held while the user pays, see [section 6.2, constraints and limitations](#62-constraints-and-limitations)
4. another 2 bugs were found by the tests after the changes, [see section 8.6 debug](#86-debugging)

<div style="page-break-after: always;"></div>


### 8.6 debugging

as mentioned in [section 8.5](#85-cost-of-the-change), two tests failed after the changes.

- **Test T13 (two payments from one wallet).** `pay_fetchUser` read the wallet balance without a lock. With a balance of 700 and two payments of 670 at the same moment, both read 700. The database rule `balance >= 0` stopped the second payment, so no money was lost, but the user saw a generic error instead of *insufficient balance*.
- **Test T14 (Back button).** After a successful payment the browser stored the order in `localStorage`. The processing page (`pay-mediator.js`) sent the order to `/PaymentOrder` every time it was loaded, so pressing *Back* from the confirmation page sent the same order again. The seats were already the user's own, so the server answered 409 and the screen said that a seat was just taken and that the user was not charged, although the money had already been taken.

**Change.**

```js
// pay-mediator.js: before sending
if (details.submitted) {
    window.location.replace('../../OrderConfirm/OrderConfirm.html');
    return;
}
// after a successful answer
details.submitted = true;
localStorage.setItem('details', JSON.stringify(details));
```

```sql
-- queries.js: pay_fetchUser now locks the wallet row until the transaction ends
SELECT u.uid, w.balance FROM user_infor u JOIN wallet w ON u.uid = w.uid
WHERE u.id = $1 FOR UPDATE OF w
```

<div style="page-break-after: always;"></div>

**Result**:The two tests were run again successfully.


| Test | Before | After |
| --- | --- | --- |
| T14 Back after paying | "seat was just taken, you were not charged", while the money had been taken | The confirmation page is shown, and the database holds one order and one ticket per seat |
| T13 Two payments of 670 from a wallet of 700 | `success` and a generic `error` | `insufficientBalance` and `success`; the balance is 30.00 |

Note that the second change works because the seat rows are already locked with `FOR UPDATE` ([section 5.6](#56-locking-seats)),  
the wallet row now gets the same treatment, so the order of locking is the same in every payment and two payments cannot wait for each other.


<div style="page-break-after: always;"></div>


### 8.7 pros and cons of the program design

- **pros**:
1. the price is always calculated by the server itself instead of trusting data received from front-end browser
2. double booking is refused by the database itself(row locks and a unique index)
3. every payment and refund is one transaction, so a failure never leaves half an order and pollutes the database.
4. all sql queries are stored in `queries.js`, and one function draws the seat grid for two pages.

- **cons**:
1. there is  no login credential assigned by the server. (see [section 6.2 constraints and limitations](#62-constraints-and-limitations) point 3)
2. the admin tools have no server-side identity verification. (see [section 6.2 constraints and limitations](#62-constraints-and-limitations) point 4)
3. seats are not held when the user pays his/her order. (see [section 6.2 constraints and limitations](#62-constraints-and-limitations) point 1)

<div style="page-break-after: always;"></div>


### 8.8 Algorithms optimization
1. the opera list is grouped by using a **hash table** in one pass, thus its complexity is $O(n)$ instead of $O(n^{2})$. (see [section 2.2.5 hashmap](#225-maphashmap))
2. an exact name is found by binary search on a sorted copy, complexity=$O(\log{(n)})$ , (see [section 4.2.2 linear/binary search](#422-linear-search-binary-search))
3. quick sort pushes the larger range first, so its stack never holds more than about $\log_{2}{(n)}$ ranges (see [section 2.2.1 stack](#221-stack))
4. the database finds a live ticket for a seat through the unique index instead of reading every ticket (see [section 2.1.2 quick lookup index](#212-quick-look-up-index))


<div style="page-break-after: always;"></div>


### 8.9 Evaluation regarding the targets

Recall the targets mentioned in [section 1.1, Overview](#11-overview):


```markdown
A user can:
- search for an opera;
- choose his/her seats on a grid seat map;
- pay with a virtual wallet;
- refund the whole order on request  

An administrator can:  
- create gift codes;  
- monitoring and manage seat status;  
```


| Target | Evidence | Result |
| :---: | :---: | :---: |
| Search for an opera, with sorting and fuzzy matching | section[4.1](#41-sort), [4.2](#42-others); tests 27 and the search screenshots | Met |
| Choose seats on a grid map | section[3.3](#33-choose-seats), [5.1](#51-seat-grid); tests 1, 3-7, 9, 12 | Met |
| Pay with a virtual wallet | section[3.5](#35-payment-and-transaction), [5.5](#55-payment-transaction); tests 1, 2, 13, 14, 28 | Met |
| Refund a whole order | section[3.7](#37-settings); tests 15, 16 | Met (a part of an order cannot be refunded) |
| Sign up, verify, sign in, reset the password | section [3.4](#34-authentication); tests 18-23 | Partly met: the passwords are salted and hashed, but the server does not issue a login credential (section [6.2](#62-constraints-and-limitations), point 3) |
| Administrator tools: gift codes, seat monitor and blocking | Section [3.8](#38-admin-tools); tests 10, 11 | Partly met: the routes have no server-side check (section [6.2](#62-constraints-and-limitations), point 4) |



<div style="page-break-after: always;"></div>

## 9. Conclusion

the final program lets a user:
- search for an opera,
- choose real seats on a seat map,
- pay with a wallet and refund an order,

lets an administrator:
- create gift codes
- block seats

the major change, from zone tickets to a seat map, made the server hold responsibility for prices and seats, so a user can no longer change the price or buy a seat that is already taken.

the tests after the changes found two more bugs ( see [section 8.6,debugging](#86-debugging)), which showed me that two requests arriving at the same moment must be tested on purpose, not only one request at a time.

the biggest limitation left is that the server does not issue a login token( see [section 6.2 constraints and limitations](#62-constraints-and-limitations), point 3)  
if the project were started from scratch again, this would be added at the beginning, because adding it later creates a heavy workload as it would need to change every route.


<div style="page-break-after: always;"></div>
     

## 10. Reference

Google. (n.d.). Google Fonts. https://fonts.google.com/

MailerSend. (n.d.). MailerSend: Transactional email API. https://www.mailersend.com

Pinterest. (n.d.). Lyrics of "*L'amour est un oiseau rebelle*" [Pin]. https://www.pinterest.com/pin/199988039694668685/

URBTIX. (n.d.). URBTIX: Hong Kong ticketing. https://urbtix.hk

MCL cinema. (n.d.) MCL cinema: ticketing. https://www.mclcinema.com/

Wikipedia. (n.d.). Carmen. https://en.wikipedia.org/wiki/Carmen