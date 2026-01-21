---
name: appfolio-automation-movezen
description: Comprehensive guide for automating AppFolio property management software. Covers Chrome extensions, Playwright browser automation, selector strategies, DOM patterns, and field references for building robust integrations with AppFolio's dynamic AJAX interface.
---

# AppFolio Automation Skill by MoveZen

## CRITICAL WARNING

**AppFolio is 100% dynamic. Everything loads via AJAX. Nothing is static. If you ignore this, you will fail.**

This is not a typical web application. AppFolio:
- Loads form fields dynamically when Edit is clicked
- Does NOT navigate to new pages - content appears in place
- Has View Mode and Edit Mode - fields only exist in Edit Mode
- Changes DOM structure frequently
- Uses complex nested selectors
- Employs anti-automation measures
- Heavy JavaScript that loads/changes content after page renders

**Any automation approach - Chrome extension, Playwright, Puppeteer, or future tools - must account for this reality.**

---

# Part 1: AppFolio Core Concepts

## Why AppFolio Breaks Automation

Understanding WHY AppFolio is difficult helps you build robust solutions:

| Challenge | Impact | Mitigation |
|-----------|--------|------------|
| Dynamic selectors | Button IDs/classes change frequently | Use stable anchors (headings, labels) |
| Heavy JavaScript | Content loads after page render | Wait strategies, polling |
| AJAX everywhere | No page navigation, content swaps in-place | Monitor DOM changes, not URL changes |
| View/Edit modes | Fields only exist in Edit mode | Check mode before interacting |
| Iframes and modals | Elements hidden in nested contexts | Frame handling, modal waits |
| Session complexity | Multi-step flows break if you miss something | State management, storage |
| Anti-bot measures | May detect and block automation | Human-like timing, avoid detection patterns |

## View Mode vs Edit Mode

This is the #1 source of automation failures:

```
VIEW MODE                          EDIT MODE
┌─────────────────────┐           ┌─────────────────────┐
│ Marketing Info      │           │ Marketing Info      │
│ ─────────────────── │  click    │ ─────────────────── │
│ Title: Nice Home    │  ────►    │ Title: [input field]│
│ Desc: Beautiful...  │  edit     │ Desc: [textarea]    │
│                     │           │ [Save] [Cancel]     │
│ [Edit link]         │           │                     │
└─────────────────────┘           └─────────────────────┘

Fields like #unit_marketing_title    Fields NOW EXIST in DOM
DO NOT EXIST in View Mode            and can be manipulated
```

**Rule: Always verify you're in Edit mode before trying to fill fields.**

## URL Patterns and Page Detection

AppFolio uses predictable URL patterns. Use these for page detection:

```javascript
// Core page patterns
const PAGE_PATTERNS = {
  // Properties
  property: /\/properties\/(\d+)$/,
  propertyEdit: /\/properties\/(\d+)\/edit/,
  propertyNew: /\/properties\/new/,

  // Units
  unit: /\/units\/(\d+)$/,
  unitEdit: /\/units\/(\d+)\/edit/,

  // Tenants/Occupancies
  occupancy: /\/occupancies\/(\d+)$/,
  tenant: /\/tenants\/(\d+)$/,

  // Owners
  owner: /\/owners\/(\d+)$/,
  ownerNew: /\/owners\/new/,

  // Applications
  rentalApplication: /\/rental_applications/,

  // Workflows
  moveInFlow: /\/move_in_flow/,

  // Financial
  accounting: /\/accounting/,

  // Listings
  listings: /\/listings/,
};

// Usage example
function detectPage(url) {
  for (const [pageName, pattern] of Object.entries(PAGE_PATTERNS)) {
    if (pattern.test(url)) {
      return pageName;
    }
  }
  return 'unknown';
}
```

## Section Structure

AppFolio sections follow a consistent pattern. Understanding this helps you navigate the DOM:

```
#section_name_show
  └── section
        ├── div.card-header (with h2 title and edit link)
        │     ├── div.d-inline-flex.align-items-center
        │     │     └── h2 (section title)
        │     └── div.d-inline-flex.hide_on_print
        │           └── a.js-edit-block (edit link)
        └── div.card-body (content - changes between View/Edit)
```

### Common Section IDs

| Section | ID |
|---------|-----|
| Property Information | `#property_information_show` |
| Rental Information (SFR) | `#sfr_rental_information_show` |
| Rental Information (Unit) | `#unit_rental_information_show` |
| Marketing Information (SFR) | `#sfr_marketing_information_show` |
| Marketing Information (Unit) | `#unit_marketing_information_show` |
| Lease Information | `#occupancy_lease_show` |
| Monthly Charges | `#occupancy_monthly_charges_show` |
| Tenant Status | `#tenant_status_show` |
| Keys Information | `#keys_information_show` |
| Maintenance | `#property_maintenance_show` |
| Upcoming Activities | `#upcoming_activities` |
| Occupancy Summary | `#js-occupancy-summary` |

## Property vs Unit Detection

Some pages handle both properties and units. Detect which you're on:

```javascript
function detectPropertyType() {
  // Try property-specific selectors first
  if (document.querySelector('#sfr_rental_information_show')) {
    return 'property'; // Single-family property page
  }
  if (document.querySelector('#unit_rental_information_show')) {
    return 'unit'; // Multi-family unit page
  }
  return 'unknown';
}

// AppFolio uses 'sfr' internally for single-family
function getSelectorPrefix() {
  const type = detectPropertyType();
  return type === 'property' ? 'sfr' : 'unit';
}
```

---

# Part 2: Selector Strategy

## The Golden Rule

**NEVER trust auto-generated IDs or classes. ALWAYS anchor to stable elements.**

This applies to ALL automation tools - Chrome extensions, Playwright, Puppeteer, Selenium, etc.

## Selector Priority Order

When finding elements, prefer selectors in this order (most stable to least stable):

1. **Semantic roles**: `getByRole('button', { name: 'Submit' })`
2. **Text content**: `getByText('Submit Payment')`
3. **Labels**: `getByLabel('Email Address')`
4. **ARIA attributes**: `aria-label`, `aria-describedby`
5. **Test IDs**: `data-testid` (if present - rare in AppFolio)
6. **Relative navigation from stable anchors**: Find heading, navigate to nearby button
7. **CSS selectors**: LAST RESORT

## Red Flags - Unstable Selectors

If you see these patterns, the selector WILL break:

```javascript
// BAD - Random strings
'#submit-83hf92kd'
'.btn-x7k2p'

// BAD - Hash-like patterns
'[data-v-a8f3d2]'
'#component-8x7k2'

// BAD - Auto-incrementing numbers that change
'#item-47'
'#row_12345'

// BAD - Framework-generated classes
'.css-1a2b3c4'
'.sc-bdVaJa'
```

## Green Flags - Stable Selectors

These patterns are generally safe:

```javascript
// GOOD - Human-readable IDs
'#unit_marketing_title'
'#property_address_attributes_city'

// GOOD - Semantic HTML
'button[type="submit"]'
'input[type="email"]'

// GOOD - Descriptive ARIA
'[aria-label="Close dialog"]'
'[aria-describedby="help-text"]'

// GOOD - Text content
'text=Submit Payment'
'h2:has-text("Marketing Information")'

// GOOD - Form labels
'label:has-text("Email") + input'
```

## The Stable Anchor Pattern

The most robust approach for dynamic sites: find a stable element first, then navigate relative to it.

```javascript
// FRAGILE - Direct ID that might change
document.querySelector('#submit-btn-x9k2f').click();

// ROBUST - Find by stable heading, navigate to button
const section = document.querySelector('h2:has-text("Payment Information")');
const container = section.closest('.card') || section.parentElement.parentElement;
const submitBtn = container.querySelector('button:has-text("Submit")');
submitBtn.click();
```

### Finding Edit Links by Heading (Recommended Pattern)

```javascript
function findEditLinkByHeading(headingText) {
  const allH2s = document.querySelectorAll('h2');
  for (const h2 of allH2s) {
    if (h2.textContent?.includes(headingText)) {
      // Try parent card structure
      const section = h2.closest('div[class*="card"]') || h2.parentElement?.parentElement;
      if (section) {
        const link = section.querySelector('a.js-edit-block, a[href*="edit"]');
        if (link) return link;
      }
      // Try sibling container
      const container = h2.closest('div.d-inline-flex');
      if (container?.parentElement) {
        const link = container.parentElement.querySelector('a.js-edit-block');
        if (link) return link;
      }
    }
  }
  return null;
}

// Usage
const editLink = findEditLinkByHeading('Marketing Information');
if (editLink) editLink.click();
```

---

# Part 3: Chrome Extension Development

## Core Principles for Extensions

### 1. NEVER Assume Fields Exist

```javascript
// WRONG - Will fail 90% of the time
document.querySelector('#unit_marketing_title').value = 'Test';

// RIGHT - Check first, then act
const field = document.querySelector('#unit_marketing_title');
if (field) {
  field.value = 'Test';
} else {
  // Field doesn't exist - trigger edit mode and poll
}
```

### 2. ALWAYS Use Polling for Dynamic Content

```javascript
function waitForElement(selector, callback, maxAttempts = 30) {
  let attempts = 0;
  const poll = setInterval(() => {
    attempts++;
    const element = document.querySelector(selector);
    if (element) {
      clearInterval(poll);
      callback(element);
    } else if (attempts >= maxAttempts) {
      clearInterval(poll);
      console.error(`Timeout waiting for: ${selector}`);
    }
  }, 200);
}

// Usage
waitForElement('#unit_marketing_title', (field) => {
  field.value = 'My Title';
});
```

### 3. ALWAYS Use setTimeout for Sequential Operations

AppFolio needs time between actions. Chain with delays:

```javascript
// Click edit
document.querySelector('.js-edit-block').click();

setTimeout(() => {
  // Fill first field
  document.querySelector('#field1').value = 'value1';

  setTimeout(() => {
    // Fill second field
    document.querySelector('#field2').value = 'value2';

    setTimeout(() => {
      // Click save
      document.querySelector('#save_button').click();
    }, 500);
  }, 500);
}, 500);
```

### 4. ALWAYS Dispatch Change Events for Dropdowns

```javascript
// WRONG - Value set but AppFolio doesn't see it
document.querySelector('#property_property_type').value = 'Single-Family';

// RIGHT - Dispatch change event
const select = document.querySelector('#property_property_type');
select.value = 'Single-Family';
select.dispatchEvent(new Event('change', { 'bubbles': true }));
```

### 5. ALWAYS Add Console Logging

```javascript
console.log('MoveZen: Starting operation');
console.log('MoveZen: Field found:', !!field);
console.log('MoveZen: Value set:', field?.value);
console.log('MoveZen: Edit link:', editLink?.href);
```

## Chrome Storage for Data Passing

AppFolio pages don't share state. Use Chrome storage to pass data between pages:

### Save Data
```javascript
chrome.storage.sync.set({
  moveDate: '01/15/2026',
  rate: '1500',
  deposit: '1500',
  petFee: '300'
}, () => {
  console.log('Data saved');
});
```

### Retrieve Data
```javascript
chrome.storage.sync.get(['moveDate', 'rate', 'deposit', 'petFee'], (items) => {
  console.log('Move Date:', items.moveDate);
  console.log('Rate:', items.rate);
  document.querySelector('#field').value = items.rate;
});
```

### Local Storage (Larger Data)
```javascript
// Save
chrome.storage.local.set({ people: arrayOfPeople }, () => {});

// Retrieve
chrome.storage.local.get(['people'], (result) => {
  const people = result.people || [];
});
```

## Handling Select Dropdowns

### By Value
```javascript
const select = document.querySelector('#unit_bedrooms');
select.value = '3';
select.dispatchEvent(new Event('change', { 'bubbles': true }));
```

### By Option Text
```javascript
const select = document.querySelector('#property_property_type');
const option = select.querySelector('option[value="Single-Family"]');
option.selected = true;
select.dispatchEvent(new Event('change', { 'bubbles': true }));
```

### By Index
```javascript
const select = document.querySelector('#unit_bathrooms');
// 0=blank, 1=0.5, 2=0.75, 3=1, 4=1.5, 5=2, 6=2.5, 7=3, etc.
select.options[5].selected = true; // 2 bathrooms
select.dispatchEvent(new Event('change', { 'bubbles': true }));
```

### Finding Option by Partial Text
```javascript
const options = document.querySelectorAll('#own_id > option');
for (let i = 0; i < options.length; i++) {
  if (options[i].innerText.startsWith('John Smith')) {
    options[i].selected = true;
    break;
  }
}
```

## Handling Checkboxes

```javascript
// Check a checkbox
const checkbox = document.getElementById('owner_email_owner_packet');
checkbox.checked = true;
checkbox.dispatchEvent(new Event('change', { 'bubbles': true }));

// Uncheck
checkbox.checked = false;
checkbox.dispatchEvent(new Event('change', { 'bubbles': true }));
```

## DOM Manipulation Patterns

### Inject a Button
```javascript
const targetElement = document.querySelector('#page_title');
targetElement.insertAdjacentHTML(
  'beforebegin',
  '<button class="btn btn-primary" id="myButton">Click Me</button>'
);
document.getElementById('myButton').addEventListener('click', myFunction);
```

### Move Section to Top
```javascript
const sectionToMove = document.querySelector('#keys_information_show > section');
const targetParent = document.querySelector('#property_information_show > section');
targetParent.parentNode.insertBefore(sectionToMove, targetParent);
```

### Scroll to Element
```javascript
const element = document.querySelector('#occupancy_monthly_charges_show');
element.scrollIntoView({ behavior: 'smooth' });
```

## Complete Chrome Extension Workflow Example

```javascript
function fillMarketingInfo(data) {
  console.log('MoveZen: Starting marketing fill');

  // Check if already in edit mode
  const titleField = document.getElementById('unit_marketing_title');

  if (titleField) {
    // Already in edit mode - fill directly
    console.log('MoveZen: Edit mode active, filling fields');
    performFill(data);
  } else {
    // Need to click edit first
    console.log('MoveZen: Clicking edit link');
    const editLink = findEditLinkByHeading('Marketing Information');

    if (!editLink) {
      console.error('MoveZen: Edit link not found');
      return;
    }

    editLink.click();

    // Poll for fields
    let attempts = 0;
    const poll = setInterval(() => {
      attempts++;
      console.log('MoveZen: Polling attempt', attempts);

      const title = document.getElementById('unit_marketing_title');
      if (title) {
        clearInterval(poll);
        console.log('MoveZen: Fields loaded, filling');
        performFill(data);
      } else if (attempts >= 30) {
        clearInterval(poll);
        console.error('MoveZen: Timeout waiting for fields');
      }
    }, 200);
  }
}

function performFill(data) {
  // Title
  const title = document.getElementById('unit_marketing_title');
  if (title) title.value = data.title;

  // Description
  const desc = document.getElementById('unit_marketing_description');
  if (desc) desc.value = data.description;

  // Available date
  const avail = document.getElementById('unit_available_on');
  if (avail) avail.value = data.availableDate;

  console.log('MoveZen: Fill complete');

  // Optionally save
  setTimeout(() => {
    const saveBtn = document.getElementById('save_button');
    if (saveBtn) saveBtn.click();
  }, 500);
}
```

---

# Part 4: Playwright Browser Automation

## When to Use Playwright vs Chrome Extensions

| Use Case | Recommended Tool |
|----------|------------------|
| User runs automation manually | Chrome Extension |
| Scheduled/background automation | Playwright |
| Complex multi-page workflows | Playwright |
| Quick DOM manipulation | Chrome Extension |
| Testing/CI integration | Playwright |
| Production automation service | Playwright |

## Playwright Setup for AppFolio

### Basic Configuration
```javascript
const { chromium } = require('playwright');

const browser = await chromium.launch({
  headless: false, // Set true for production
  slowMo: 100, // Slow down for debugging
});

const context = await browser.newContext({
  viewport: { width: 1920, height: 1080 },
  userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
});

const page = await context.newPage();
```

### Session Persistence (Avoid Re-Login)
```javascript
// Save session after login
await context.storageState({ path: 'appfolio-session.json' });

// Reuse session in future runs
const context = await browser.newContext({
  storageState: 'appfolio-session.json'
});
```

## Playwright Selector Strategies

### Preferred: Semantic Selectors
```javascript
// By role (most stable)
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByRole('textbox', { name: 'Email' }).fill('test@example.com');

// By label
await page.getByLabel('Property Name').fill('123 Main St');

// By text
await page.getByText('Marketing Information').click();

// By placeholder
await page.getByPlaceholder('Enter address').fill('123 Main St');
```

### Stable Anchor Navigation
```javascript
// Find stable heading, navigate to elements within that section
const section = page.locator('h2:has-text("Payment Information")');
await section.locator('..').getByRole('button', { name: 'Submit' }).click();

// Find by column header in tables
const table = page.locator('table:has(th:text("Invoice Number"))');
const row = table.locator('tr:has-text("INV-2024-001")');
await row.getByRole('button', { name: 'View' }).click();
```

### Fallback: CSS Selectors
```javascript
// Only when semantic selectors don't work
await page.locator('#unit_marketing_title').fill('Nice Home');

// Combine with has-text for stability
await page.locator('button:has-text("Save")').click();
```

## Wait Strategies for AppFolio

### Wait for Network Idle
```javascript
// After navigation, wait for AJAX to settle
await page.goto(url, { waitUntil: 'networkidle' });

// After clicking, wait for network
await page.click('.js-edit-block');
await page.waitForLoadState('networkidle');
```

### Wait for Elements
```javascript
// Wait for element to appear
await page.waitForSelector('#unit_marketing_title');

// Wait for element to disappear (loading spinner)
await page.waitForSelector('.loading-spinner', { state: 'hidden' });

// Wait for text to appear
await page.waitForSelector('text=Changes saved');
```

### Custom Wait Conditions
```javascript
// Wait for dynamic content
await page.waitForFunction(() => {
  return document.querySelector('.status')?.textContent !== 'Loading...';
});

// Wait for element count
await page.waitForFunction(() => {
  return document.querySelectorAll('.list-item').length > 0;
});
```

### Timeout Configuration
```javascript
// Set reasonable timeouts for slow pages
await page.goto(url, { waitUntil: 'networkidle', timeout: 60000 });

// Longer timeout for specific actions
await page.click('button', { timeout: 30000 });

// Global timeout configuration
const context = await browser.newContext({
  timeout: 30000, // 30 seconds default
});
```

## Handling AppFolio Modals and Frames

### Modal Dialogs
```javascript
// Wait for modal to appear
await page.waitForSelector('.modal.show');

// Interact with modal content
await page.locator('.modal').getByRole('button', { name: 'Confirm' }).click();

// Wait for modal to close
await page.waitForSelector('.modal', { state: 'hidden' });
```

### Iframe Content
```javascript
// Get frame by name or URL pattern
const frame = page.frameLocator('iframe[name="editor"]');
await frame.locator('#content').fill('Hello');

// Or by index
const frame = page.frameLocator('iframe').first();
```

## Error Recovery in Playwright

### Retry with Fallback Selectors
```javascript
async function clickSubmit(page) {
  try {
    await page.click('button:has-text("Submit")', { timeout: 5000 });
  } catch (error) {
    // Try alternative selector
    try {
      await page.click('button:has-text("Continue")', { timeout: 5000 });
    } catch (error2) {
      // Last resort - any submit button
      await page.click('button[type="submit"]');
    }
  }
}
```

### Verify State Before Proceeding
```javascript
// Check if login was successful
const isLoggedIn = await page.locator('text=Welcome back').isVisible();
if (!isLoggedIn) {
  throw new Error('Login failed');
}

// Check if edit mode is active
const editField = await page.locator('#unit_marketing_title').isVisible();
if (!editField) {
  // Click edit and wait
  await page.click('.js-edit-block');
  await page.waitForSelector('#unit_marketing_title');
}
```

## Complete Playwright Workflow Example

```javascript
const { chromium } = require('playwright');

async function updateMarketingInfo(propertyUrl, data) {
  const browser = await chromium.launch({ headless: false });

  // Use saved session to skip login
  const context = await browser.newContext({
    storageState: 'appfolio-session.json'
  });

  const page = await context.newPage();

  try {
    // Navigate to property
    await page.goto(propertyUrl, { waitUntil: 'networkidle' });

    // Find and click Marketing Information edit link
    const marketingSection = page.locator('h2:has-text("Marketing Information")');
    const editLink = marketingSection.locator('..').locator('a.js-edit-block');
    await editLink.click();

    // Wait for edit form to load
    await page.waitForSelector('#unit_marketing_title');

    // Fill fields
    await page.locator('#unit_marketing_title').fill(data.title);
    await page.locator('#unit_marketing_description').fill(data.description);
    await page.locator('#unit_available_on').fill(data.availableDate);

    // Save
    await page.click('#save_button');

    // Wait for save to complete
    await page.waitForSelector('text=Changes saved', { timeout: 10000 });

    console.log('Marketing info updated successfully');

  } catch (error) {
    console.error('Failed to update marketing info:', error.message);
    // Take screenshot for debugging
    await page.screenshot({ path: 'error-screenshot.png' });
    throw error;
  } finally {
    await browser.close();
  }
}
```

---

# Part 5: API Integration (Limited)

## AppFolio API Status

AppFolio has limited API capabilities. Most automation requires browser-based approaches.

### Known API Endpoints

AppFolio provides some data export APIs for reporting. Check your AppFolio account settings for:
- Data export endpoints
- Webhook configurations
- Third-party integration settings

### Alternative: Scraping with Authentication

When APIs aren't available, use authenticated browser automation (Playwright) to:
1. Log in and establish session
2. Navigate to data pages
3. Extract data from DOM or export files
4. Process downloaded reports

### Future API Considerations

If AppFolio expands API access, this section will be updated with:
- Authentication patterns (OAuth, API keys)
- Rate limiting guidance
- Endpoint documentation
- Data models

---

# Part 6: Field Reference

## Marketing Fields (Edit Mode Only)

| Field | ID |
|-------|-----|
| Marketing Title | `#unit_marketing_title` |
| Marketing Description | `#unit_marketing_description` |
| Available Date | `#unit_available_on` |
| Listing Type | `#unit_unit_listing_type_listing_type` |

## Property Fields

| Field | ID |
|-------|-----|
| Street Address | `#property_address_attributes_address1` |
| City | `#property_address_attributes_city` |
| State | `#property_address_attributes_state` |
| Zip | `#property_address_attributes_postal_code` |
| Property Type | `#property_property_type` |
| Portfolio | `#property_portfolio_id` |
| Year Built | `#property_year_built` |
| Management Start | `#property_management_start_date` |
| NSF Fee | `#property_nsf_fee_amount` |
| Site Manager First | `#property_site_manager_attributes_first_name` |
| Site Manager Last | `#property_site_manager_attributes_last_name` |

## Unit Fields

| Field | ID |
|-------|-----|
| Bedrooms | `#unit_bedrooms` |
| Bathrooms | `#unit_bathrooms` |
| Advertised Rent | `#unit_advertised_rent` |
| Rent Ready | `#unit_rent_ready` |
| Description/Notes | `#unit_description` |
| Application Fee | `#unit_application_fee` |
| Cats Allowed | `#unit_marketing_info_cats` |
| Dogs Allowed | `#unit_marketing_info_dogs` |
| Additional Lease Info | `#unit_unit_detail_attributes_additional_lease_information` |
| Use Market Rent | `#unit_use_market_rent_for_advertisement` |

## Lease Fields

| Field | ID |
|-------|-----|
| Move-In Date | `#future_tenant_expected_move_in` |
| Lease Start | `#lease_start_on` |
| Lease End | `#lease_end_on` |
| Monthly Charge Amount | `#lease_monthly_lease_charge_details_attributes_0_amount` |
| Monthly Charge GL | `#lease_monthly_lease_charge_details_attributes_0_gl_account_id` |
| Monthly Charge Desc | `#lease_monthly_lease_charge_details_attributes_0_description` |
| Monthly Charge Freq | `#lease_monthly_lease_charge_details_attributes_0_frequency` |

## Owner Fields

| Field | ID |
|-------|-----|
| First Name | `#owner_contact_info_attributes_first_name` |
| Last Name | `#owner_contact_info_attributes_last_name` |
| Phone | `#owner_contact_info_attributes_phone_numbers_attributes_0_number` |
| Email | `#owner_contact_info_attributes_emails_attributes_0_email_address` |
| Maintenance Notes | `#owner_maintenance_notes` |
| Email Owner Packet | `#owner_email_owner_packet` |

## Tenant Charge Fields

| Field | ID |
|-------|-----|
| Amount | `#tenant_invoice_form_amount` |
| GL Account | `#tenant_invoice_form_gl_account_id` |
| Description | `#tenant_invoice_form_description` |
| Move-In Date | `#tenant_invoice_form_move_in_date` |
| Posted On | `#tenant_invoice_form_posted_on` |
| Add Another | `#add-another` |

## Management Fee Fields

| Field | ID |
|-------|-----|
| Fee Percentage | `#property_management_fee_policy_percentage` |
| Minimum Fee | `#property_management_fee_policy_minimum` |
| No Fees If Vacant | `#property_management_fee_policy_no_fees_if_vacant` |
| Lease Fee Percent | `#property_lease_fee_percent` |
| Lease Fee Flat | `#property_lease_fee_flat` |
| Lease Fee Type Flat | `#property_lease_fee_type_flat` |
| Renewal Fee Flat | `#property_renewal_fee_setting_renewal_fee_flat` |
| Renewal Fee Type Flat | `#property_renewal_fee_setting_renewal_fee_type_flat` |

## Bank Account Fields

| Field | ID |
|-------|-----|
| Bank Account 1 | `#property_bank_account_associations_attributes_0_bank_account_id` |
| Bank Account 2 | `#property_bank_account_associations_attributes_1_bank_account_id` |

## Property List Fields

| Field | ID |
|-------|-----|
| Property List 1 | `#property_visible_property_list_memberships_attributes_0_property_list_id` |
| Property List 2 (Metro) | `#property_visible_property_list_memberships_attributes_1_property_list_id` |

## Lease Template Fields

| Field | ID |
|-------|-----|
| Move-In Lease | `#lease_settings_default_form_templates_default_move_in_lease_form_templates_attributes_0_remote_template_id` |
| Renewal Lease | `#lease_settings_default_form_templates_default_renewal_lease_form_templates_attributes_0_remote_template_id` |
| MTM Lease | `#lease_settings_default_form_templates_default_mtm_lease_form_templates_attributes_0_remote_template_id` |
| Renewal Notice | `#lease_settings_default_renewal_notice_template_id` |
| Lead Paint Addendum | `#lease_settings_default_form_templates_default_move_in_lease_form_templates_attributes_1_remote_template_id` |

## GL Account Codes (MoveZen Specific)

| Code | Description |
|------|-------------|
| 5 | Security Deposit |
| 15 | Rent Income |
| 17 | Last Month Rent |
| 92 | Second to Last Month |
| 95 | Pet Fee |
| 107 | Filter Change |
| 111 | Move-In Processing |

---

# Part 7: Common Buttons and Actions

## Save Button
```javascript
// Chrome Extension
document.querySelector('#save_button').click();

// Playwright
await page.click('#save_button');
```

## Continue Button
```javascript
// Chrome Extension
document.querySelector('#continue_button').click();

// Playwright
await page.click('#continue_button');
```

## Add Another (Has Many Fields)
```javascript
// Chrome Extension - Single add button
document.querySelector('.js-has-many-fields-add.hmf-add').click();

// Chrome Extension - Multiple add buttons (get by index)
const addButtons = document.querySelectorAll('.js-has-many-fields-add.hmf-add');
addButtons[0].click(); // First add button
addButtons[6].click(); // 7th add button

// Playwright
await page.locator('.js-has-many-fields-add.hmf-add').first().click();
await page.locator('.js-has-many-fields-add.hmf-add').nth(6).click();
```

## Post to Listings
```javascript
// Chrome Extension
document.querySelector('.js-post-task.js-post-link').click();

// Playwright
await page.click('.js-post-task.js-post-link');
```

---

# Part 8: Testing and Debugging

## Testing Strategy

### Run Tests Multiple Times
1. Run script 3-5 times in a row
2. Clear cache and cookies between some runs
3. Test in different viewport sizes
4. Test with slow network conditions (throttling)

### When a Selector Breaks
1. Don't just update the ID/class
2. Refactor to use stable anchor approach
3. Document why previous selector failed
4. Add fallback selectors if possible

## Debugging Checklist

When automation fails:

1. Add `console.log` at start of function
2. Log whether target element exists
3. Log element value after setting
4. Check browser console for errors
5. Verify you're in Edit mode (not View mode)
6. Verify URL pattern matches expected page
7. Try longer delays between operations
8. Check if element ID changed (rare but possible)
9. Verify chrome.storage has expected data
10. Test selector in browser console first

## Timing Guidelines

| Operation | Recommended Delay |
|-----------|-------------------|
| After click edit | Poll every 200ms, max 30 attempts |
| Between field fills | 0ms (immediate) |
| Before save click | 500ms |
| Between section edits | 500-1000ms |
| After AJAX load | 200-500ms |
| Complex multi-step flows | 1000-1500ms between steps |

---

# Part 9: Anti-Patterns

## DON'T DO THIS

```javascript
// DON'T: Assume fields exist without checking
document.querySelector('#field').value = 'x'; // Will error if null

// DON'T: Use page load events for dynamic content
window.onload = () => { fillFields(); }; // Fields won't exist yet

// DON'T: Set dropdown without dispatching event
select.value = 'x'; // AppFolio won't see the change

// DON'T: Chain operations without delays
editLink.click();
fillFields(); // Will fail - fields not loaded yet
saveButton.click(); // Will fail

// DON'T: Ignore errors
document.querySelector('#field').value = 'x'; // Crashes on null

// DON'T: Skip logging
// (then wonder why nothing works)

// DON'T: Use auto-generated selectors
document.querySelector('#btn-x8k2f9').click(); // Will break

// DON'T: Trust XPath with position indexes
//xpath=//div[3]/button[2] // Will break when DOM changes
```

---

# Part 10: Quick Reference

## The 5 Rules (Chrome Extensions)

1. **Check before act** - Always verify elements exist
2. **Poll don't wait** - Use intervals, not page load
3. **Dispatch events** - Dropdowns need change events
4. **Chain with delays** - setTimeout between operations
5. **Log everything** - console.log is your friend

## The 5 Rules (Playwright)

1. **Use semantic selectors** - roles, labels, text over CSS
2. **Anchor to stable elements** - headings, section titles
3. **Wait properly** - networkidle, waitForSelector
4. **Handle state** - verify edit mode, check login
5. **Recover from errors** - fallbacks, screenshots

## Selector Priority (All Tools)

1. Role/semantic (`getByRole`, `[role="button"]`)
2. Text content (`has-text`, `:contains`)
3. Label (`getByLabel`, `label + input`)
4. ARIA (`aria-label`)
5. Relative navigation (stable anchor + traverse)
6. CSS selectors (LAST RESORT)

---

*Document Version: 2.0*
*Created: January 2026*
*Organization: MoveZen Property Management*
