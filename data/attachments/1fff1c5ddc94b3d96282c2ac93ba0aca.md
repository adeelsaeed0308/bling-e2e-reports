# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: admin/destructive-crud.spec.ts >> Destructive CRUD mutate @destructive @crud @admin >> products — create (details+media) → delete
- Location: tests/e2e/admin/destructive-crud.spec.ts:137:3

# Error details

```
Error: expect(locator).toBeEnabled() failed

Locator: getByRole('button', { name: /Publish Product|Save & Continue|Save/i })
Expected: enabled
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "toBeEnabled" getByRole('button', { name: /Publish Product|Save & Continue|Save/i }) with timeout 60000ms
  - waiting for getByRole('button', { name: /Publish Product|Save & Continue|Save/i })

```

```yaml
- img "Bling"
- navigation:
  - link "Dashboard":
    - /url: /dashboard
    - img
    - text: Dashboard
  - paragraph: Overview
  - link "Telemetry":
    - /url: /telemetry
    - img
    - text: Telemetry
  - paragraph: Catalog
  - img
  - text: Products
  - button:
    - img
  - link "Media Library":
    - /url: /media-library
    - img
    - text: Media Library
  - paragraph: Finance
  - link "Earnings & Payout":
    - /url: /partner/earnings-payout
    - img
    - text: Earnings & Payout
  - paragraph: Orders
  - link "Orders":
    - /url: /orders
    - img
    - text: Orders
  - link "Transactions":
    - /url: /transactions
    - img
    - text: Transactions
  - link "Cancel & Refund":
    - /url: /admin/cancel-refund
    - img
    - text: Cancel & Refund
  - paragraph: Inventory
  - link "Stock Overview":
    - /url: /products/inventory
    - img
    - text: Stock Overview
  - link "Warehouses":
    - /url: /warehouse
    - img
    - text: Warehouses
  - paragraph: Customers
  - link "Users Management":
    - /url: /users-management
    - img
    - text: Users Management
  - link "Wallets":
    - /url: /wallet
    - img
    - text: Wallets
  - paragraph: Delivery
  - link "Riders":
    - /url: /riders
    - img
    - text: Riders
  - paragraph: Support
  - link "Support Tickets":
    - /url: /support-tickets
    - img
    - text: Support Tickets
  - paragraph: Marketing
  - link "Promotions":
    - /url: /marketing/promotion
    - img
    - text: Promotions
  - link "Social Campaigns":
    - /url: /marketing/social-media
    - img
    - text: Social Campaigns
  - link "Promo Codes":
    - /url: /marketing/promo-codes
    - img
    - text: Promo Codes
  - link "Referral code":
    - /url: /marketing/referral-code
    - img
    - text: Referral code
  - link "Waiting List":
    - /url: /marketing/waiting-list
    - img
    - text: Waiting List
  - paragraph: Administration
  - link "Admin Users":
    - /url: /admins
    - img
    - text: Admin Users
  - link "Roles & Permissions":
    - /url: /roles
    - img
    - text: Roles & Permissions
  - link "Settings":
    - /url: /settings
    - img
    - text: Settings
- text: AS
- paragraph: Adeel Saeed
- paragraph: adeelsaeed0308@gmail.com
- banner:
  - button "Notifications":
    - img
    - text: "16"
  - button "Language":
    - img
    - text: English
    - img
  - button "Adeel Saeed Super Admin":
    - img
    - paragraph: Adeel Saeed
    - paragraph: Super Admin
    - img
- main:
  - link:
    - /url: /admin/products
    - img
  - heading "Add Product" [level=1]
  - button "1 Product Details"
  - button "2 Media"
  - text: Step 1 of 2
  - heading "Company" [level=3]
  - text: Select Company *
  - combobox:
    - text: Select company
    - img
  - heading "Product Detail" [level=3]
  - text: Product Name*
  - textbox "Product Name*":
    - /placeholder: Product Name
    - text: E2E Prod 055680
  - text: Description *
  - button "Bold":
    - img
  - button "Italic":
    - img
  - button "Underline":
    - img
  - button "Strikethrough":
    - img
  - button "Insert Link":
    - img
  - button "Ordered list":
    - img
  - button "Bulleted list":
    - img
  - button "Indent":
    - img
  - button "Outdent":
    - img
  - button "Code block":
    - img
  - paragraph: Automated product description for E2E Prod 055680
  - paragraph: 56/2000
  - heading "Price and Discount" [level=3]
  - text: Product Price*
  - textbox "Product Price*":
    - /placeholder: Enter price
    - text: "2500"
  - text: Discount Price (Optional)
  - textbox "Discount Price (Optional)":
    - /placeholder: Enter discount price
  - switch [checked]
  - text: Allow Offers on this Product
  - heading "Promo Code (Optional)" [level=3]
  - text: Promo Code
  - textbox "Promo Code":
    - /placeholder: e.g. PROMO-2026
  - text: Percentage
  - textbox "Percentage":
    - /placeholder: Enter Percentage
  - text: Usage Limit
  - textbox "Usage Limit":
    - /placeholder: Enter Usage Limit
  - text: Start Date
  - textbox "Select date"
  - button "Select date":
    - img
  - text: End Date
  - textbox "Select date"
  - button "Select date":
    - img
  - heading "Product Classification" [level=3]
  - text: Product Category*
  - combobox: Select Category
  - text: Product category is required Brand*
  - combobox: Select Brand
  - text: Brand is required Model*
  - combobox [disabled]: Select Brand First
  - text: Model is required Reference Number (Optional)
  - textbox "Reference Number (Optional)":
    - /placeholder: Enter reference number
  - text: Gender (Optional)
  - combobox: Men
  - text: Condition*
  - combobox: New
  - text: Product Year*
  - textbox "Product Year*":
    - /placeholder: Enter year
    - text: "2026"
  - text: Color (Optional)
  - textbox "Search or add colors..."
  - heading "Box & Papers" [level=3]
  - text: Box & Paper*
  - combobox: Select Input
  - text: Box & Papers is required
  - img "Upload"
  - paragraph: Drop your files here or browse
  - paragraph: "Maximum size: 5MB"
  - heading "Uploaded Files:" [level=4]
  - img
  - paragraph: product-1.png
  - paragraph: 0.00 MB
  - button:
    - img
  - img
  - paragraph: product-2.png
  - paragraph: 0.00 MB
  - button:
    - img
  - img
  - paragraph: product-3.png
  - paragraph: 0.00 MB
  - button:
    - img
  - img
  - paragraph: product-4.png
  - paragraph: 0.00 MB
  - button:
    - img
  - img
  - paragraph: product-5.png
  - paragraph: 0.00 MB
  - button:
    - img
  - button "Cancel"
  - button "Next"
- alert
```

# Test source

```ts
  66  |     await fillTestId(page, "input-name", name);
  67  |     await fillTestId(page, "input-code", code);
  68  |     const value = page.getByTestId("input-value");
  69  |     if ((await value.count()) > 0) await value.fill("10");
  70  | 
  71  |     const kind = page.getByRole("combobox").first();
  72  |     if ((await kind.count()) > 0) {
  73  |       await kind.click();
  74  |       const opt = page.getByRole("option").first();
  75  |       if ((await opt.count()) > 0) await opt.click();
  76  |     }
  77  | 
  78  |     // Start/End dates are required — calendar text inputs accept parseable dates.
  79  |     const start = new Date();
  80  |     start.setDate(start.getDate() + 1);
  81  |     const end = new Date();
  82  |     end.setDate(end.getDate() + 30);
  83  |     const toYmd = (d: Date) => d.toISOString().slice(0, 10);
  84  |     await fillDatePickerByLabel(page, /Start Date/i, toYmd(start));
  85  |     await fillDatePickerByLabel(page, /End Date/i, toYmd(end));
  86  | 
  87  |     await page.getByRole("button", { name: /Create Promo Code/i }).click();
  88  |     await expect(page.getByText(name).or(page.getByText(code)).first()).toBeVisible({
  89  |       timeout: 60_000,
  90  |     });
  91  | 
  92  |     const editedName = `${name} EDIT`;
  93  |     const openedEdit =
  94  |       (await searchAndOpenRowAction(page, code, "row-action-edit")) ||
  95  |       (await openRowAction(page, "row-action-edit"));
  96  |     expect(openedEdit).toBeTruthy();
  97  |     await fillTestId(page, "input-name", editedName);
  98  |     await page
  99  |       .getByRole("button", { name: /Save Changes|Save/i })
  100 |       .first()
  101 |       .click();
  102 |     await expect(page.getByText(editedName).first()).toBeVisible({ timeout: 45_000 });
  103 | 
  104 |     const search = page.getByPlaceholder(/search/i);
  105 |     if ((await search.count()) > 0) {
  106 |       await search.first().fill(code);
  107 |       await page.waitForTimeout(800);
  108 |     }
  109 |     const openedDelete = await openRowMenuTextAction(page, /^Delete$/i);
  110 |     expect(openedDelete).toBeTruthy();
  111 |     await confirmDialogAction(page, /^Delete$/i);
  112 |   });
  113 | 
  114 |   test("categories — create with logo → delete", async ({ page }) => {
  115 |     const name = uniqueTag("E2E_CatMut");
  116 |     await page.goto("/products/categories");
  117 |     await clickCreateTrigger(page, /Add Category/i);
  118 |     await fillTestId(page, "input-name", name);
  119 |     await uploadFirstFileInput(page, LOGO_FIXTURE);
  120 |     await page
  121 |       .getByRole("button", { name: /Save Category|Save/i })
  122 |       .first()
  123 |       .click();
  124 |     await expect(page.getByText(name).first()).toBeVisible({ timeout: 60_000 });
  125 | 
  126 |     const search = page.getByPlaceholder(/search/i);
  127 |     if ((await search.count()) > 0) {
  128 |       await search.first().fill(name);
  129 |       await page.waitForTimeout(800);
  130 |     }
  131 |     const openedDelete = await openRowMenuTextAction(page, /^Delete$/i);
  132 |     expect(openedDelete).toBeTruthy();
  133 |     await confirmDialogAction(page, /^Delete$/i);
  134 |     await expect(page.getByText(name)).toHaveCount(0, { timeout: 45_000 });
  135 |   });
  136 | 
  137 |   test("products — create (details+media) → delete", async ({ page }) => {
  138 |     test.setTimeout(180_000);
  139 |     // Product name forbids underscores; description is Quill (no input-description testid).
  140 |     const name = uniqueProductName("E2E Prod");
  141 |     await page.goto("/products/new", { waitUntil: "domcontentloaded" });
  142 | 
  143 |     // Required selects (company / category / brand / model) before name assert.
  144 |     const combos = page.getByRole("combobox");
  145 |     const count = await combos.count();
  146 |     for (let i = 0; i < Math.min(count, 8); i++) {
  147 |       const box = combos.nth(i);
  148 |       if (!(await box.isEnabled())) continue;
  149 |       await box.click();
  150 |       const opt = page.getByRole("option").first();
  151 |       if ((await opt.count()) > 0) await opt.click();
  152 |       else await page.keyboard.press("Escape");
  153 |     }
  154 | 
  155 |     await fillTestId(page, "input-productName", name);
  156 |     await fillProductDescription(page, `Automated product description for ${name}`);
  157 |     const price = page.getByTestId("input-price");
  158 |     if ((await price.count()) > 0) await price.fill("2500");
  159 | 
  160 |     const next = page.getByRole("button", { name: /^Next$/i });
  161 |     await expect(next).toBeVisible({ timeout: 15_000 });
  162 |     await next.click();
  163 | 
  164 |     await uploadProductImages(page);
  165 |     const publish = page.getByRole("button", { name: /Publish Product|Save & Continue|Save/i });
> 166 |     await expect(publish).toBeEnabled({ timeout: 60_000 });
      |                           ^ Error: expect(locator).toBeEnabled() failed
  167 |     await publish.click();
  168 | 
  169 |     await page.goto("/admin/products");
  170 |     const search = page.getByPlaceholder(/search/i);
  171 |     if ((await search.count()) > 0) {
  172 |       await search.first().fill(name);
  173 |       await page.waitForTimeout(1000);
  174 |     }
  175 |     await expect(page.getByText(name).first()).toBeVisible({ timeout: 60_000 });
  176 | 
  177 |     const opened = await openRowMenuTextAction(page, /^Delete$/i);
  178 |     expect(opened).toBeTruthy();
  179 |     await confirmDialogAction(page, /^Delete$/i);
  180 |   });
  181 | });
  182 | 
```