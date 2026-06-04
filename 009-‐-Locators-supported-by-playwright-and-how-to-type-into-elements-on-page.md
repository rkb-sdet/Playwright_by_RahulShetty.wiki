Here’s a clear, structured summary of your lecture on **Playwright locators and typing into elements**:

***

# ✅ Playwright Locators & Typing Into Elements

## 🕒 Timeouts in Playwright

* **Assertion timeout (`expect`)**:
  * Default: **5 seconds**
  * Waits for a condition (e.g., element visible, title present)
* **Test timeout (global)**:
  * Default: **30 seconds**
  * Entire test must complete within this

👉 If an element is not found within these limits → test fails.

***

## 🔎 Locating Elements in Playwright

Playwright needs a **selector** to find elements on a page.

### Supported locator types:

* ✅ CSS Selectors (recommended)
* ⚠️ XPath (supported but *not recommended*)

***

## 🧩 How to Create a CSS Selector

### Step 1: Inspect Element

Right-click → **Inspect** → check attributes:

* `id`
* `class`
* `name`
* `type`
* etc.

***

### Step 2: Build Selector Using Rules

#### ✅ By ID (most reliable)

```css
#username
```

or

```css
input#username
```

***

#### ✅ By Class

```css
.input-class
```

***

#### ✅ By Attribute

```css
[name="username"]
[type="password"]
```

***

### 💡 Tips

* ID → use `#`
* Class → use `.`
* Any attribute → `[attribute="value"]`
* Tag name is optional

***

## 🔧 Using `page.locator()`

```javascript
await page.locator('#username')
```

👉 This tells Playwright **where the element is**

***

## ⌨️ Typing Into Input Fields

### ❌ Deprecated Method

```javascript
await page.locator('#username').type('Rahul');
```

### ✅ Recommended Method (`fill`)

```javascript
await page.locator('#username').fill('Rahul Shetty');
```

👉 Use `fill()` going forward (type is deprecated)

***

## 🔑 Example: Login Form Automation

```javascript
await page.goto('https://example.com/login');

// Enter username
await page.locator('#username').fill('Rahul Shetty');

// Enter password
await page.locator('[type="password"]').fill('learning');

// Click login button
await page.locator('#signInBtn').click();
```

***

## 🧪 What Happens in Flow

1. `goto()` → opens webpage
2. `locator()` → finds element
3. `fill()` → enters text
4. `click()` → performs action

***

## 🧰 Tools for Building Selectors

### Recommended Chrome Extensions:

* ✅ **SelectorsHub**
* ✅ **ChroPath**

👉 Helps you:

* Test selectors live
* See how many elements match
* Validate correctness

***

## ⚠️ Important Notes

* Always use **`await`** (Playwright is async)
* Prefer **unique selectors** (avoid duplicates)
* Use **ID when available** (fastest & reliable)
* Replace all `type()` with **`fill()`**

***

## ✅ Key Takeaways

* Playwright relies on **selectors to find elements**
* **CSS selectors are preferred**
* Use `page.locator()` to target elements
* Use `fill()` to enter text
* Use `click()` for actions
* Validate selectors using browser tools/plugins

***
