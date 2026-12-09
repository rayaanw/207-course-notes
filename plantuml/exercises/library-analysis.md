# Chapter 8 exercises: library analysis

Written answers for Chapter 8, Questions 1 and 2. The diagram these refer to is
[library-uml-starter.puml](library-uml-starter.puml).

The specification:

> *A library lets members borrow items. Each item has a title and a unique
> catalogue number. Books can be borrowed for three weeks; DVDs can be borrowed
> for one week. Some items are reference-only and cannot be borrowed at all.
> Members log in with a member number and can place a hold on an item that is
> currently on loan. Librarians can add new items to the catalogue and can waive
> a member's late fee.*

---

## Question 1: Noun–verb analysis

### Step 1: Nouns (candidate classes)

| Noun | Keep or reject | Reason |
|---|---|---|
| library | **reject** (for now) | It's the whole system, not one thing inside it. Q2 brings it back. |
| member | **keep**: `Member` | A person with their own data (member number, late fee) and actions |
| item | **keep**: `Item` | The general thing being catalogued |
| title | reject, so **attribute** | A plain String belonging to an item |
| catalogue number | reject, so **attribute** | A unique String identifying an item |
| book | reject (merged) | Differs from a DVD only in loan period, so it's a value, not a class (see step 3) |
| DVD | reject (merged) | Same as book |
| three weeks / one week | reject, so **attribute value** | The value of `loanPeriodDays` (21 or 7) |
| reference-only item | **keep**: `ReferenceItem` | Behaves differently: it can't be borrowed at all |
| member number | reject, so **attribute** | Belongs to `Member` |
| hold | **keep**: `Hold` | Must be remembered, and links a member to an item |
| loan / "on loan" | reject, so **attribute** (for now) | Stored as `onLoan` on the item. Reconsidered in Q2. |
| librarian | **keep**: `Librarian` | A person with different permissions from a member |
| catalogue | **keep**: `Catalogue` | Holds all items, so you can add to and search it |
| late fee | reject, so **attribute** | A number on `Member` |

### Step 2: Verbs (responsibilities)

| Verb phrase | Responsibility | Assigned to |
|---|---|---|
| members **borrow** items | mark an item as on loan to a member | `BorrowableItem.borrow(member)` |
| items **have** a title and catalogue number | report own title and number | `Item.getTitle()`, `getCatalogueNumber()` |
| books/DVDs **can be borrowed for** N weeks | know own loan period | `BorrowableItem.getLoanPeriodDays()` |
| reference-only items **cannot be borrowed** | no `borrow` operation at all | `ReferenceItem` does **not** implement `Borrowable` |
| members **log in** with a member number | check a member number | `Member.logIn(memberNumber)` |
| members **place a hold** on an item | create a hold and record it | `Member.placeHold(item)` and `BorrowableItem.addHold(hold)` |
| item is **currently on loan** | report loan status | `BorrowableItem.isOnLoan()` |
| librarians **add new items** to the catalogue | insert an item | `Librarian.addItem(...)` calls `Catalogue.addItem(item)` |
| librarians **waive** a member's late fee | reset a fee to 0 | `Librarian.waiveLateFee(member)` calls `Member.waiveLateFee()` |

### Step 3: Inheritance vs interface decisions

**Book vs DVD: field, not subclass.** The only difference is the loan period,
which is just a number. Separate `Book` and `DVD` classes would contain
identical code, so one `BorrowableItem` class with a `loanPeriodDays` field is
simpler. *Trade-off:* if books and DVDs later gain different behaviour (DVDs
needing a region code, say), subclasses would become worth it.

**Reference-only items: interface.** "Cannot be borrowed at all" means some
items don't have a `borrow` operation. Putting `borrow()` on `Item` would force
`ReferenceItem` to have a `borrow()` that throws an error, which is a trap for
callers. So `borrow()` lives on a `Borrowable` interface, and only
`BorrowableItem` implements it. The compiler then stops anyone borrowing a
reference item.

**Member and Librarian: common `Person` superclass.** Both are people the
library knows about, so the shared `name` goes in an abstract `Person`. *Caveat:*
the specification doesn't say what else they share. Does a librarian log in? Can
a librarian borrow? If librarians can also borrow, `Librarian extends Member`
might fit better. The spec doesn't settle this, so `Person` is the safer
minimum.

**Catalogue holds items: aggregation.** `Catalogue "1" o-- "*" Item`: one
catalogue has many items, and items aren't destroyed if the catalogue is.

---

## Question 2: Scenario walk-through

> **Scenario:** A member places a hold on an item that is currently on loan.

### First pass, using the diagram as drawn

| # | Step | Responsible class | Collaborates with | Problem found? |
|---|---|---|---|---|
| 1 | The member logs in with their member number | `Member.logIn` | — | ⚠️ **Gap A.** A `Member` object can't find itself from a number. Something must look up "which member has number M123?" |
| 2 | The member finds the item they want | `Catalogue.find(catalogueNumber)` | `Item` | ⚠️ **Gap B.** `find` returns an `Item`, but holds are only allowed on borrowable items |
| 3 | Check that the item is currently on loan | `BorrowableItem.isOnLoan()` | — | ✅ |
| 4 | Create the hold | `Member.placeHold(item)` | `Hold` | ✅ creates `new Hold(member, item)` |
| 5 | Record the hold so it's remembered | `BorrowableItem.addHold(hold)` | `Hold` | ⚠️ **Gap C.** The `Member`–`Hold` association needs `Member` to store its holds too, but `Member` has no field for them |
| 6 | When the item comes back, the first member waiting should get it | ? | `Hold`, `Member` | ⚠️ **Gap D.** There's no `return()` operation, and nothing says which hold is first |

### Fixes, then walking through again

| Gap | Fix to the diagram |
|---|---|
| A | Add a `Library` class with `- members : List<Member>` and `+ findMember(memberNumber : String) : Member`. Move login there: `Library.logIn(memberNumber) : Member`. |
| B | `Member.placeHold` takes a `Borrowable`, not an `Item`. The caller checks `item instanceof Borrowable` first, so reference items are rejected before a hold is created. |
| C | Add `- holds : List<Hold>` to `Member`, so a member can list their own holds. |
| D | Add `+ returnItem() : void` to `Borrowable`, and keep holds in arrival order (a queue), so the first `Hold` in the list is next. |

**Second pass:**
1. `Library.logIn("M123")` finds and returns the `Member`. ✅
2. `Catalogue.find("C42")` returns an `Item`, and the caller checks it's `Borrowable`. ✅
3. `isOnLoan()` returns true, so a hold makes sense. ✅
4. `member.placeHold(item)` creates the `Hold`. ✅
5. The hold is added to the item's queue and to the member's list. ✅
6. Later, `item.returnItem()` sets `onLoan = false` and looks at the first hold in its queue to find who's next. ✅

Every step now has a responsible class, so the design is stable.

### Which class should know whether an item is on loan?

**Candidate 1: the item itself** (`BorrowableItem` with an `onLoan` field). This
is the current design.
- *Makes easy:* `item.isOnLoan()` is instant and obvious, and the hold check in
  step 3 needs no searching.
- *Makes awkward:* there's nowhere natural for **who** borrowed it or **when
  it's due**, which late fees need. Adding `borrower` and `dueDate` fields to the
  item starts overloading it, and there's no loan history.

**Candidate 2: a `Loan` class**, owned by `Library` (or a `LoanRegistry`), where
each `Loan` records member, item, borrow date and due date.
- *Makes easy:* due dates, late fees ("which loans are overdue?"), a member's
  borrowing history, and librarians reviewing loans. This is where the rejected
  noun "loan" comes back as a real class.
- *Makes awkward:* "is this item on loan?" means searching the loans for an
  active one. You need a lookup such as a `Map<Item, Loan>` to keep it fast.
  There's also more code and more classes.

**Candidate 3: the member** (each `Member` keeps a list of borrowed items).
- *Makes easy:* "what do I have out?" for one member.
- *Makes awkward:* checking one item means searching **every** member, which is
  the wrong direction for this scenario. Rejected.

**Verdict:** for this small spec, **the item** is simplest. Once late fees are
taken seriously (the spec mentions waiving them, so they exist), a **`Loan`
class** is the better long-term home, because the fee depends on the due date,
which belongs to a loan rather than to the item or the member.
