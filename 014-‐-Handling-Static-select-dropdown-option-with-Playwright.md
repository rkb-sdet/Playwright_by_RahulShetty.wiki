Here are your **world-class, practical + coding-focused notes** for:

# 🚀 Handling Static Dropdowns & Radio Buttons in Playwright

***

# 🎯 1. What You Will Learn

✅ How to handle **static dropdowns (`<select>`)**\
✅ How to select options using `selectOption()`\
✅ How to handle **radio buttons**\
✅ How to deal with **non-unique locators**\
✅ Intro to **Playwright Inspector (debugging tool)**

***

# 🧩 2. Types of Dropdowns

***

## ✅ Static Dropdown (SELECT-based)

👉 HTML structure:



***

✅ Called:

* Static dropdown
* Select dropdown

***

## ✅ Key Property

👉 Options are already present in DOM\
👉 No dynamic loading

***

***

# 🧪 3. Handling Static Dropdown

***

## ✅ Step 1: Locate Dropdown

***

### ✅ Example Selector

```javascript
const dropdown = page.locator('select.form-control');
```

***

### 🧠 Insight

```text
select → tag name
.form-control → class
```

👉 Always combine:

* Tag + class → ensure uniqueness ✅

***

***

## ✅ Step 2: Select Option

***

### ✅ Method

```javascript
await dropdown.selectOption('consult');
```

***

### 🧠 What This Does

* Finds `<option>` with:



* Selects it automatically ✅

***

***

## ✅ FULL EXAMPLE

```javascript
const { test } = require('@playwright/test');

test('Dropdown Example', async ({ page }) => {

    await page.goto('https://example.com');

    const dropdown = page.locator('select.form-control');

    await dropdown.selectOption('consult');

});
```

***

# 🔍 4. Key Rule for Dropdowns

***

👉 Use value attribute:

```javascript
await dropdown.selectOption('value_here');
```

***

## ✅ NOT Recommended

```javascript
selectOption('Consultant') // ❌ visible text — can break
```

***

✅ Always prefer:

```javascript
selectOption('consult') // ✅ stable
```

***

***

# 🧱 5. Handling Non-Unique Locators

***

## ❌ Problem

```javascript
.page.locator('.form-control')
```

👉 Matches multiple elements → ❌

***

## ✅ Solution

Use **tag + class**

```javascript
select.form-control
```

***

✅ Result:

* Unique targeting
* Avoid strict mode error

***

***

# 🔘 6. Handling Radio Buttons

***

## ✅ Key Concept

👉 Radio buttons are just clickable elements

***

## ✅ Action

```javascript
await locator.click();
```

***

***

# 🧪 7. Example: Select “User” Radio Button

***

## ✅ Problem

Same class used → multiple elements

```javascript
.page.locator('.checkmark') // matches multiple
```

***

## ✅ Solution 1: Use `.first()`, `.last()`

```javascript
await page.locator('.checkmark').last().click();
```

***

👉 Selects:

* Last radio button (User)

***

***

## ✅ Solution 2: Use `.nth(index)`

```javascript
await page.locator('.checkmark').nth(1).click();
```

***

👉 Index:

```text
0 = Admin
1 = User ✅
```

***

***

# ⚠️ 8. Handling Popup After Radio Click

***

## ✅ Scenario

After clicking radio → popup appears

***

👉 Example:

```text
"Are you sure?"
```

***

## ✅ Solution

Since it's a **web popup (not browser alert)**:

👉 Handle like normal element

```javascript
await page.locator('#okayBtn').click();
```

***

***

# 🧠 9. Auto-Wait Advantage Again

***

### ✅ Example

```javascript
await popupButton.click();
```

***

✅ Playwright will:

* Wait until popup appears
* Then click ✅

***

👉 No manual wait required

***

***

# 🧪 10. Complete Working Example

***

```javascript
const { test } = require('@playwright/test');

test('UI Controls', async ({ page }) => {

    await page.goto('https://example.com');

    // Dropdown
    const dropdown = page.locator('select.form-control');
    await dropdown.selectOption('consult');

    // Radio Button
    const radio = page.locator('.checkmark').last();
    await radio.click();

    // Handle popup
    const okButton = page.locator('#okayBtn');
    await okButton.click();

});
```

***

***

# 🔍 11. Playwright Inspector (Debugging Tool)

***

## ✅ What is it?

👉 GUI debugger tool

***

## ✅ How to use

```javascript
await page.pause();
```

***

***

### ✅ What It Shows

* Step-by-step execution
* Highlights elements
* Allows manual debugging

***

### 🧠 Use Cases

* Debug failing tests
* Verify locators
* Analyze flow

***

***

# ⚠️ 12. Important Notes

***

## ✅ Remove `page.pause()` in real tests

👉 Used only for debugging

***

***

## ✅ Always use `await`

```javascript
await dropdown.selectOption('consult');
```

***

***

## ✅ Prefer stable locators

```javascript
select.form-control ✅
.form-control ❌
```

***

***

# 🔑 13. Key Takeaways

***

✅ Static dropdowns → use `selectOption()`\
✅ Always use **value attribute**

✅ Radio buttons = simple click\
✅ Use `.first() / .last() / .nth()` for multiple matches

✅ Web popups → handled as normal elements

✅ Playwright auto-waits → simplifies code

***

# 💡 Final Insight

***

> 🔥 Dropdowns and radio buttons are simple — but **locator quality defines test stability**

***

👉 Combine:

* ✅ Strong locators
* ✅ Auto-wait
* ✅ Clean structure

👉 Result = **Reliable automation**

***

# 🚀 What’s Next?

***

👉 Next lecture:

# ✅ Assertions for UI Controls

* Verify dropdown selection
* Validate radio button checked state

***
