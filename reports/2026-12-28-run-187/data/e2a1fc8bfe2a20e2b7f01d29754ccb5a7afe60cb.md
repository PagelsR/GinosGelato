# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: gelato-e2e.spec.ts >> Bowl Cup order with checkout
- Location: e2e/gelato-e2e.spec.ts:79:5

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: locator('h2')
Expected substring: "Order Confirmed!"
Received string:    "💳 Payment Information"
Timeout: 50ms

Call log:
  - Expect "toContainText" locator('h2') with timeout 50ms
  - waiting for locator('h2')
    33 × locator resolved to <h2 class="text-2xl font-semibold text-gray-800 mb-6">💳 Payment Information</h2>
       - unexpected value "💳 Payment Information"

```

```yaml
- heading "💳 Payment Information" [level=2]
```

# Test source

```ts
  34  |   await page.getByRole('button', { name: '🎨 Start Creating Your Ice' }).click();
  35  |   await page.getByRole('heading', { name: 'Waffle Cone' }).click();
  36  |   await page.getByText('🍪Cookies & CreamCrushed Oreo').click();
  37  |   await page.getByText('🧈Salted CaramelSweet caramel').click();
  38  |   await page.locator('div').filter({ hasText: /^☕Hot Fudge\+\$0\.75$/ }).first().click();
  39  |   await page.locator('div').filter({ hasText: /^🌈Rainbow Sprinkles\+\$0\.50$/ }).first().click();
  40  |   await page.locator('div').filter({ hasText: /^🍪Graham Cracker\+\$0\.75$/ }).first().click();
  41  |   // Add to cart
  42  |   await page.getByRole('button', { name: '🛒 Add to Cart' }).click();
  43  |   // Wait for item to be added and navigate to cart
  44  |   await expect(page.getByText('Added to Cart!')).toBeVisible();
  45  |   await page.getByRole('link', { name: '🛒 Cart' }).click();
  46  |   // Proceed to checkout
  47  |   await page.getByRole('button', { name: '💳 Proceed to Checkout' }).click();
  48  |   // Fill customer info
  49  |   await page.getByRole('textbox', { name: 'Enter your first name' }).fill(disneyCustomers[0].firstName);
  50  |   await page.getByRole('textbox', { name: 'Enter your last name' }).fill(disneyCustomers[0].lastName);
  51  |   await page.getByRole('textbox', { name: 'your@email.com' }).fill(disneyCustomers[0].email);
  52  |   await page.getByRole('textbox', { name: '(555) 123-' }).fill(disneyCustomers[0].phone);
  53  |   
  54  |   // Continue to next step
  55  |   await page.getByRole('button', { name: 'Continue to Delivery →' }).click();
  56  |   
  57  |   // Select pickup method
  58  |   await page.getByText('🏪Store PickupReady in 15').click();
  59  |   
  60  |   // Continue to payment
  61  |   await page.getByRole('button', { name: 'Continue to Payment →' }).click();
  62  |   
  63  |   // Fill payment info
  64  |   await page.getByRole('textbox', { name: 'John Doe' }).fill(`${disneyCustomers[0].firstName} ${disneyCustomers[0].lastName}`);
  65  |   await page.getByRole('textbox', { name: '5678 9012 3456' }).fill(disneyCustomers[0].card);
  66  |   await page.getByRole('textbox', { name: 'MM/YY' }).fill('12/25');
  67  |   await page.getByRole('textbox', { name: '123', exact: true }).fill('456');
  68  |   await page.getByRole('button', { name: /💳 Complete Order/ }).click();
  69  |   
  70  |   // FLAKY: Randomly use unrealistic timeout (40% of runs)
  71  |   if (isFlaky) {
  72  |     await expect(page.getByText('Order Confirmed!')).toBeVisible({ timeout: 100 });
  73  |   } else {
  74  |     await expect(page.getByText('Order Confirmed!')).toBeVisible();
  75  |   }
  76  |   await expect(page.getByText(/GG\d{6}-\d{5}/)).toBeVisible(); // GGyyMMdd-##### confirmation number
  77  | });
  78  | 
  79  | test('Bowl Cup order with checkout', async ({ page }) => {
  80  |   // FLAKY TEST: 40% chance of failure due to race condition
  81  |   const isFlaky = Math.random() < 0.4;
  82  |   
  83  |   await page.goto('/');
  84  |   await page.getByRole('button', { name: '🎨 Start Creating Your Ice' }).click();
  85  |   
  86  |   // Select Bowl Cup container
  87  |   await page.getByRole('heading', { name: 'Bowl Cup' }).click();
  88  |   
  89  |   // Select 2 flavors - use simpler text matching
  90  |   await page.getByText('🍓Strawberry', { exact: false }).click();
  91  |   await page.getByText('🍫Chocolate', { exact: false }).click();
  92  |   
  93  |   // Add 4 toppings (any)
  94  |   await page.locator('div').filter({ hasText: /^☕Hot Fudge\+\$0\.75$/ }).first().click();
  95  |   await page.locator('div').filter({ hasText: /^🌈Rainbow Sprinkles\+\$0\.50$/ }).first().click();
  96  |   await page.locator('div').filter({ hasText: /^🍪Graham Cracker\+\$0\.75$/ }).first().click();
  97  |   
  98  |   // Add to cart
  99  |   await page.getByRole('button', { name: '🛒 Add to Cart' }).click();
  100 |   
  101 |   // Wait for item to be added and navigate to cart
  102 |   await expect(page.getByText('Added to Cart!')).toBeVisible();
  103 |   await page.getByRole('link', { name: '🛒 Cart' }).click();
  104 |   
  105 |   // Proceed to checkout
  106 |   await page.getByRole('button', { name: '💳 Proceed to Checkout' }).click();
  107 |   
  108 |   // Fill customer info (Step 1)
  109 |   await page.getByRole('textbox', { name: 'Enter your first name' }).fill(disneyCustomers[1].firstName);
  110 |   await page.getByRole('textbox', { name: 'Enter your last name' }).fill(disneyCustomers[1].lastName);
  111 |   await page.getByRole('textbox', { name: 'your@email.com' }).fill(disneyCustomers[1].email);
  112 |   await page.getByRole('textbox', { name: '(555) 123-' }).fill(disneyCustomers[1].phone);
  113 |   
  114 |   // Continue to next step
  115 |   await page.getByRole('button', { name: 'Continue to Delivery →' }).click();
  116 |   
  117 |   // Select pickup method (Step 2)
  118 |   await page.getByText('🏪Store PickupReady in 15').click();
  119 |   
  120 |   // Continue to payment
  121 |   await page.getByRole('button', { name: 'Continue to Payment →' }).click();
  122 |   
  123 |   // Fill payment info (Step 3)
  124 |   await page.getByRole('textbox', { name: 'John Doe' }).fill(`${disneyCustomers[1].firstName} ${disneyCustomers[1].lastName}`);
  125 |   await page.getByRole('textbox', { name: '5678 9012 3456' }).fill(disneyCustomers[1].card);
  126 |   await page.getByRole('textbox', { name: 'MM/YY' }).fill('12/25');
  127 |   await page.getByRole('textbox', { name: '123', exact: true }).fill('789');
  128 |   
  129 |   await page.getByRole('button', { name: /💳 Complete Order/ }).click();
  130 |   
  131 |   // FLAKY: Randomly skip waiting for confirmation (40% of runs)
  132 |   if (isFlaky) {
  133 |     // Race condition: check immediately without proper wait
> 134 |     await expect(page.locator('h2')).toContainText('Order Confirmed!', { timeout: 50 });
      |                                      ^ Error: expect(locator).toContainText(expected) failed
  135 |   } else {
  136 |     await expect(page.locator('h2')).toContainText('Order Confirmed!');
  137 |   }
  138 |   await page.getByRole('button', { name: '🏠 Back to Home' }).click();
  139 | });
  140 | 
```