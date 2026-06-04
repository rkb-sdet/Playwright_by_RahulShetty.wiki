Here are your **world-class, developer-focused notes** for:

# 🚀 Working with Locators Returning Multiple Elements in Playwright

***

# 🎯 1. What You Will Learn

✅ Difference between `type()` and `fill()`  
✅ Reusing locators (clean code practice)  
✅ Handling **multiple matching elements**  
✅ Fixing **strict mode violations**  
✅ Extracting text from lists (arrays of elements)

***

# ✍️ 2. `type()` vs `fill()` (Very Important)

***

## ✅ `type()`

```javascript
await page.locator('#username').type('Rohit');
```

👉 Adds text **character by character**  
👉 Does NOT clear existing content

***

## ✅ `fill()`

```javascript
await page.locator('#username').fill('Rohit');
```

👉 **Clears existing content first** ✅  
👉 Then enters new value

***

## 💡 Use Cases

| Method   | When to Use                      |
| -------- | -------------------------------- |
| `type()` | Simulate typing                  |
| `fill()` | Replace entire input (preferred) |

***

## ✅ Clearing Input Field

```javascript
await username.fill('');  // clears field
```

***

# 🧱 3. Best Practice: Store Locators in Variables

***

## ❌ Bad Practice (repeat locator)

```javascript
await page.locator('#username').fill('user1');
await page.locator('#username').fill('user2');
```

***

## ✅ Good Practice

```javascript
const username = page.locator('#username');
const signIn = page.locator('#login');

await username.fill('user1');
await username.fill('');
await username.fill('Rahul Shetty Academy');

await signIn.click();
```

***

✅ Benefits:

* Cleaner code
* Reusable
* Easier maintenance

***

# 🧪 4. Real Scenario: Login → Dashboard

***

### ✅ Flow

```text
1. Enter wrong data → error
2. Clear input
3. Enter correct data
4. Login
5. Navigate to dashboard
```

***

👉 Now goal:

> Extract product title from dashboard

***

# 🔍 5. Problem: Locator Returns Multiple Elements

***

## ✅ Example Locator

```css
.card-body a
```

***

### 🧠 What it means:

* `.card-body` → parent
* `a` → child (anchor tag)

***

👉 Returns:

```text
iPhone X
Samsung Note 8
Nokia Edge
Blackberry
```

***

❗ Total = 4 elements

***

# ⚠️ 6. Strict Mode Error (IMPORTANT)

***

## ❌ Code

```javascript
await page.locator('.card-body a').textContent();
```

***

## ❌ Error

```text
Strict mode violation:
locator resolved to 4 elements
```

***

### 🧠 Why?

👉 Playwright expects:

> One locator → one element

***

✅ But here:

* Locator matches multiple elements

👉 Playwright doesn't know which one to return

***

# ✅ 7. Solutions for Multiple Elements

***

# ✅ Method 1: Use `.first()`

***

```javascript
const firstProduct = await page.locator('.card-body a').first().textContent();

console.log(firstProduct);
```

***

👉 Output:

```text
iPhone X
```

***

# ✅ Method 2: Use `.nth(index)`

***

```javascript
const secondProduct = await page.locator('.card-body a').nth(1).textContent();
```

***

👉 Output:

```text
Samsung Note 8
```

***

### 🧠 Indexing

```text
0 → first
1 → second
2 → third
```

***

# ✅ Method 3: Use `.last()`

***

```javascript
const lastProduct = await page.locator('.card-body a').last().textContent();
```

***

👉 Output:

```text
Blackberry
```

***

# ✅ Method 4: Convert to Array-Like Handling (Advanced concept hint)

👉 Playwright internally treats multiple elements as **list/collection**

***

# ⚡ 8. FULL WORKING CODE (Best Practice)

***

```javascript
const { test, expect } = require('@playwright/test');

test('Handle Multiple Elements', async ({ page }) => {

    await page.goto('https://example.com');

    const username = page.locator('#username');
    const password = page.locator('#password');
    const signIn = page.locator('#login');

    // Wrong login
    await username.fill('wrong');
    await password.fill('wrong');
    await signIn.click();

    // Correct login
    await username.fill('');
    await username.fill('Rahul Shetty Academy');
    await password.fill('learning');
    await signIn.click();

    // Extract multiple elements
    const firstProduct = await page.locator('.card-body a').first().textContent();
    const secondProduct = await page.locator('.card-body a').nth(1).textContent();

    console.log(firstProduct);
    console.log(secondProduct);
});
```

***

# 🧠 9. Auto-Wait Behavior (Again Important)

***

👉 Even though dashboard takes \~3 sec to load:

```javascript
await page.locator('.card-body a').textContent();
```

✅ Playwright automatically waits  
✅ No manual wait required

***

***

# 🧩 10. CSS Selector Strategy Used

***

## ✅ Parent → Child Traversal

```css
.card-body a
```

***

### 🧠 Meaning:

```text
Find .card-body
Inside it, find <a> tag
```

***

✅ This is a **very common real-world selector pattern**

***

# ⚠️ 11. Common Mistakes

***

### ❌ Using non-unique locator

```javascript
page.locator('.card-body a').textContent(); 
```

***

✔ Always refine:

```javascript
.first()
.nth()
.last()
```

***

***

### ❌ Forgetting `await`

```javascript
page.locator(...).first().textContent(); // ❌
```

***

✅ Correct

```javascript
await page.locator(...).first().textContent();
```

***

***

### ❌ Not storing locators

👉 Leads to messy code

***

✅ Always use variables

***

# 🔑 12. Key Takeaways

***

✅ `fill()` clears input → very useful  
✅ Store locators → clean reusable code

✅ Locator can return:

* One element ✅
* Multiple elements ✅

✅ For multiple elements:

* `.first()`
* `.nth(index)`
* `.last()`

✅ Strict mode prevents ambiguity ❗

✅ Playwright auto-waits for elements ✅

***

# 💡 Final Insight (VERY IMPORTANT)

> 🔥 Real-world applications ALWAYS have multiple elements

👉 Mastering this concept = **core UI automation skill**

***

# 🚀 What’s Next?

👉 You’re moving into **advanced UI handling**, like:

* Iterating over lists
* Selecting items dynamically
* Handling collections

***

