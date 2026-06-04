Here are your **world-class, deeply practical notes** for:

# 🚀 Extracting Text & Writing Assertions in Playwright (Real Scenario)

***

# 🎯 1. What You Will Learn

✅ How to handle **dynamic UI elements (delayed messages)**  
✅ How Playwright handles **waiting automatically**  
✅ How to **extract text from UI**  
✅ How to write **powerful assertions**  
✅ Real-world debugging insights

***

# ⚠️ 2. Real Problem: Dynamic Error Message

***

## 🧠 Scenario

* User clicks **Sign In**
* Error message appears **after a delay (\~2 seconds)**
* Then disappears quickly

***

### 🔍 DOM Behavior

| State   | Style Attribute  |
| ------- | ---------------- |
| Hidden  | `display: none`  |
| Visible | `display: block` |

***

### 💡 Key Learning

👉 UI **changes dynamically**  
👉 Element may NOT exist immediately

***

# 🔥 3. Traditional Problem (Selenium)

***

❌ You must manually write waits:

```java
wait.until(elementVisible)
```

***

## ✅ Playwright Advantage

> ✅ Auto-waiting handles everything automatically

***

### 🧠 Playwright Behavior

* Tries to find element
* If not found → waits
* Keeps checking until:
  * Element appears ✅
  * OR timeout reached ❌

***

# 🎯 4. Locating Dynamic Element

***

## ✅ Using Attribute Selector

```javascript
page.locator("[style='display: block']")
```

***

## ✅ Using Partial Match (Best Practice)

```javascript
page.locator("[style*='block']")
```

***

### 🧠 Why `*`?

👉 Means **contains**

***

### 💡 Result

* Matches even partial value
* More flexible

***

# 🧪 5. Extracting Text from Element

***

## ✅ Method

```javascript
textContent()
```

***

## ✅ Example

```javascript
const errorText = await page.locator("[style*='block']").textContent();

console.log(errorText);
```

***

### 🧠 What Happens

```text
1. Playwright waits for element to appear ✅
2. Extracts text ✅
3. Prints in console ✅
```

***

# ⚡ 6. FULL WORKING CODE (Extraction Only)

***

```javascript
const { test } = require('@playwright/test');

test('Extract Error Message', async ({ page }) => {

    await page.goto('https://example.com');

    await page.fill('#username', 'wrongUser');
    await page.fill('#password', 'wrongPass');

    await page.click('#login');

    const errorText = await page.locator("[style*='block']").textContent();

    console.log(errorText);

});
```

***

# 🧠 IMPORTANT: No Manual Waits Needed

***

✅ Notice:

```javascript
await page.locator(...).textContent();
```

👉 Even if element appears after **2–3 seconds**  
👉 Playwright **waits automatically**

***

# 🚀 7. Adding Assertions (REAL TESTING)

***

## ❗ Problem

Printing is NOT testing

```javascript
console.log(errorText);
```

👉 ❌ No validation

***

## ✅ Solution: Assertion

***

## ✅ Using `toContainText`

```javascript
await expect(page.locator("[style*='block']"))
      .toContainText('Incorrect');
```

***

### 🧠 Why `toContainText`?

* Allows **partial match**
* More reliable than exact match

***

***

# ✅ FULL TEST WITH ASSERTION

***

```javascript
const { test, expect } = require('@playwright/test');

test('Validate Error Message', async ({ page }) => {

    await page.goto('https://example.com');

    await page.fill('#username', 'wrongUser');
    await page.fill('#password', 'wrongPass');

    await page.click('#login');

    await expect(page.locator("[style*='block']"))
          .toContainText('Incorrect');

});
```

***

# ⚠️ 8. Assertion Failure Scenario

***

## ❌ Wrong Assertion

```javascript
await expect(locator).toContainText('RandomText');
```

***

### 🧠 What Happens?

* Playwright waits (default \~5 sec for assertions)
* Cannot find text
* Test fails

***

### ✅ Error Output Example

```text
Expected: "RandomText"
Received: "Incorrect username/password"
```

***

# ⏱ 9. Assertion Timeout Behavior

***

## ✅ Controlled by Config

```javascript
expect: {
    timeout: 5000
}
```

***

### 🧠 Behavior

* Assertion retries for 5 seconds
* If condition still fails → ❌ test fails

***

***

# 🔍 10. Debugging Insights

***

## ✅ Playwright Report

When test fails:

* Shows step-by-step logs
* Shows expected vs actual
* Shows where failure occurred

***

### 💡 Example Flow

```text
Step 1: page.goto() → ✅
Step 2: fill() → ✅
Step 3: click() → ✅
Step 4: assertion → ❌ FAIL
```

***

# ⚡ 11. Key Concepts Combined

***

## ✅ What You Learned in One Flow

```text
Click → Wait → Locate → Extract → Assert
```

***

# 🧠 12. Important Best Practices

***

## ✅ Use Partial Match

```javascript
toContainText('Incorrect')
```

✅ More stable  
✅ Avoids exact match issues

***

## ✅ Always Use `await`

```javascript
await locator.textContent();
```

***

## ✅ Prefer Assertions over console logs

```javascript
await expect(locator).toContainText();
```

***

# ⚠️ 13. Common Mistakes

***

### ❌ Using exact match unnecessarily

```javascript
toHaveText('Incorrect username/password') // fragile
```

***

### ✅ Better

```javascript
toContainText('Incorrect')
```

***

***

### ❌ Using wrong locator

```javascript
page.locator("div.error") // may not match dynamic case
```

***

### ✅ Better dynamic locator

```javascript
page.locator("[style*='block']")
```

***

***

### ❌ Missing `await`

```javascript
locator.textContent(); // ❌
```

***

### ✅ Correct

```javascript
await locator.textContent();
```

***

# 🔑 14. Key Takeaways

***

✅ Playwright automatically **waits for elements**  
✅ No need for manual waits

✅ Use:

* `textContent()` → extract text
* `expect().toContainText()` → validate

✅ Assertions retry automatically (smart waiting)

✅ Dynamic UI handling → ✅ Playwright handles easily

***

# 💡 Final Insight (VERY IMPORTANT)

> 🔥 The combination of **auto-wait + assertions** makes Playwright extremely powerful

***

👉 In Selenium:

* You write 5–10 lines for wait

👉 In Playwright:

* ✅ Just one line works

***

# 🚀 What’s Next?

👉 Next concepts will build on this:

* More locators
* Advanced assertions
* Complex UI handling

***
