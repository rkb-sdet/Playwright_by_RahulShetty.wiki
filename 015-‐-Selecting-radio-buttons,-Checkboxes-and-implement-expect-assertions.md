Here are your **world-class, implementation-focused notes** for:

# 🚀 Handling Radio Buttons, Checkboxes & Assertions in Playwright

***

# 🎯 1. What You Will Learn

✅ How to validate **radio button selection**  
✅ Difference between **action methods vs assertion methods**  
✅ How to use `toBeChecked()`  
✅ How to validate **checkboxes (check/uncheck)**  
✅ Handling **missing assertions (workarounds)**

***

# 🧪 2. Assertions for Radio Buttons

***

## ✅ Goal

Verify that a radio button is **selected (checked)**

***

## ✅ Correct Assertion

```javascript
await expect(locator).toBeChecked();
```

***

### 🧠 What it does

* Waits until element is checked ✅
* If not checked → test fails ❌

***

## ✅ Example

```javascript
const userRadio = page.locator('.checkmark').last();

await userRadio.click();

await expect(userRadio).toBeChecked();
```

***

***

# ⚠️ 3. Important: Always Use `await`

***

## ❌ Wrong

```javascript
expect(locator).toBeChecked(); // ❌
```

***

## ✅ Correct

```javascript
await expect(locator).toBeChecked();
```

***

👉 Assertion also uses async behavior → must wait

***

# 🧠 4. Alternative Method: `isChecked()`

***

## ✅ Method

```javascript
const status = await locator.isChecked();
```

***

### ✅ Returns

```text
true  → checked
false → not checked
```

***

### ⚠️ But NOT an Assertion

👉 This only gives value → does NOT fail test

***

## ❌ Not Recommended for Testing

```javascript
console.log(await locator.isChecked());
```

👉 ❌ Just logs → no validation

***

***

# ✅ 5. Combined Usage (Advanced)

***

## ✅ Convert to Assertion

```javascript
const isSelected = await locator.isChecked();

expect(isSelected).toBe(true);
```

***

👉 Less preferred than `toBeChecked()`

***

***

# 🧪 6. Failure Scenario (Understanding Behavior)

***

## ❌ If radio button is NOT clicked

```javascript
await expect(locator).toBeChecked();
```

***

### 🧠 What happens

* Playwright waits (default \~5s)
* Checks repeatedly
* Still not selected → ❌ FAIL

***

### ✅ Error Example

```text
Expected: checked
Received: not checked
```

***

***

# ☑️ 7. Handling Checkboxes

***

## ✅ Check (Select)

```javascript
await page.locator('#terms').click();
```

***

***

## ✅ Verify Checked

```javascript
await expect(page.locator('#terms')).toBeChecked();
```

***

***

## ✅ Uncheck (SPECIAL METHOD)

```javascript
await page.locator('#terms').uncheck();
```

***

### 🧠 Why use `uncheck()`?

* Cleaner than clicking again
* Ensures element becomes unchecked

***

***

# ⚠️ 8. No Built-in `toBeUnchecked()` ❗

***

👉 Playwright does NOT provide:

```javascript
toBeUnchecked() // ❌ not available
```

***

***

# ✅ 9. Workaround for Unchecked Assertion

***

## ✅ Use `isChecked()` + Expect

```javascript
const isChecked = await page.locator('#terms').isChecked();

expect(isChecked).toBe(false);
```

***

***

## ✅ OR inline version

```javascript
expect(await page.locator('#terms').isChecked()).toBe(false);
```

***

***

# 🧪 10. Complete Working Example

***

```javascript
const { test, expect } = require('@playwright/test');

test('UI Controls Validation', async ({ page }) => {

    await page.goto('https://example.com');

    // Dropdown
    const dropdown = page.locator('select.form-control');
    await dropdown.selectOption('consult');

    // Radio Button
    const userRadio = page.locator('.checkmark').last();
    await userRadio.click();

    await expect(userRadio).toBeChecked();

    // Checkbox
    const checkbox = page.locator('#terms');
    
    await checkbox.click();

    await expect(checkbox).toBeChecked();

    // Uncheck
    await checkbox.uncheck();

    // Assertion for unchecked
    expect(await checkbox.isChecked()).toBe(false);

});
```

***

***

# 🔍 11. Execution Behavior

***

### ✅ When assertions exist:

```text
✔ Test passes → only if all validations succeed
❌ Test fails → immediately if assertion fails
```

***

👉 No need for:

```javascript
page.pause(); // ❌ not required
```

***

***

# 🧠 12. Internal Working of `expect()`

***

### ✅ Behavior

```text
1. Check condition
2. If not met → retry
3. Retry until timeout
4. Pass OR Fail
```

***

👉 Default timeout:

```text
~5 seconds (configurable)
```

***

***

# ⚠️ 13. Common Mistakes

***

### ❌ Missing await

```javascript
expect(locator).toBeChecked(); // ❌
```

***

***

### ❌ Using `isChecked()` without assertion

```javascript
await locator.isChecked(); // ❌ useless alone
```

***

***

### ❌ Not handling uncheck properly

```javascript
await checkbox.click(); // ❌ unreliable toggle
```

***

✅ Better

```javascript
await checkbox.uncheck();
```

***

***

# 🔑 14. Key Takeaways

***

✅ `toBeChecked()` → best assertion for radio/checkbox

✅ `isChecked()` → returns boolean (not assertion)

✅ `uncheck()` → clean way to deselect checkbox

✅ Use workaround for unchecked:

```javascript
expect(await locator.isChecked()).toBe(false);
```

***

✅ Assertions automatically:

* Wait
* Retry
* Validate

***

***

# 💡 Final Insight (VERY IMPORTANT)

***

> 🔥 In automation, **actions = behavior**, but **assertions = validation**

***

👉 Without assertions:

* Your script runs ✅
* But testing is meaningless ❌

***

👉 With assertions:

* Your test becomes **reliable & production-ready**

***

# 🚀 What’s Next?

***

You are now entering **advanced UI automation**, likely next:

✅ Handling dynamic elements  
✅ Loops & collections  
✅ Advanced validations

***

