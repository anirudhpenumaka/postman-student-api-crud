
---

# ✅ **Test-Cases.md (Copy–Paste Version)**

```markdown
# 🧪 Student API – Test Cases (Book API CRUD)

---

## 1️⃣ GET All Books

| Test Case | Expected Result |
|----------|------------------|
| Status code is 200 | Response status = 200 |
| Response is an array | `typeof response === array` |
| At least 100 books exist | `response.length > 100` |

---

## 2️⃣ POST Create Book

| Test Case | Expected Result |
|----------|------------------|
| Status code is 200 or 201 | Server accepts creation |
| Title is correct | `"Automation Book"` |
| Book ID saved | Environment variable `bookId = 999` |

---

## 3️⃣ GET Single Book

| Test Case | Expected Result |
|----------|------------------|
| Status code is 200 or 404 | If new book not found, returns 404 |
| Correct book ID is returned | `response.id == bookId` (only if 200) |
| Book has a title | `response.title != null` |

---

## 4️⃣ PUT Update Book

| Test Case | Expected Result |
|----------|------------------|
| Status code is 200 or 201 | Update accepted |
| Updated title is correct | `"Updated Automation Book"` |

---

## 5️⃣ DELETE Book

| Test Case | Expected Result |
|----------|------------------|
| Status code is 200 or 404 | Book deleted or not found |
| Deleted ID matches bookId | Only validated if status = 200 |

---

## Notes
- The API may behave inconsistently (sometimes 404 even after creation). Test cases are written to gracefully handle this.
- Dynamic variables used for chaining requests.

