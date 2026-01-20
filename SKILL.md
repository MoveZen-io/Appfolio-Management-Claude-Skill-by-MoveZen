---
name: appfolio-automation
description: Automate AppFolio property management software using Chrome extensions. Provides DOM selectors, field IDs, and patterns for interacting with AppFolio's dynamic AJAX interface.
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

---

## Core Principles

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

---

## Page Detection

AppFolio uses predictable URL patterns. Detect pages with regex:

```javascript
// Rental Applications
if (location.href.match(/rental_applications/)) { }

// Occupancy Page (Tenant)
if (location.href.match(/https:\/\/victoryre\.appfolio\.com\/occupancies\/[0-9]+/)) { }

// Property Page
if (location.href.match(/https:\/\/victoryre\.appfolio\.com\/properties\/[0-9]+/)) { }

// Owner Page
if (location.href.match(/https:\/\/victoryre\.appfolio\.com\/owners\/[0-9]+/)) { }

// New Owner
if (location.href.match(/https:\/\/victoryre\.appfolio\.com\/owners\/new/)) { }

// Move-In Flow
if (location.href.match(/move_in_flow/)) { }

// Accounting/Charges
if (location.href.match(/accounting/)) { }

// Add Property
if (location.href.match(/properties/)) { }

// Listings
if (location.href.match(/listings/)) { }
```

---

## Section Structure

AppFolio sections follow this pattern:

```
#section_name_show
  └── section
        ├── div.card-header (with h2 title and edit link)
        │     ├── div.d-inline-flex.align-items-center
        │     │     └── h2 (section title)
        │     └── div.d-inline-flex.hide_on_print
        │           └── a.js-edit-block (edit link)
        └── div.card-body (content)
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

---

## Finding Edit Links

Edit links have class `js-edit-block`. Find them relative to section headers:

```javascript
// Method 1: Direct section selector
const editLink = document.querySelector(
  '#unit_marketing_information_show > section > ' +
  'div.d-flex.flex-wrap.align-items-center.justify-content-between.py-2.pe-2.card-header > ' +
  'div.d-inline-flex.hide_on_print > a.js-edit-block'
);

// Method 2: Find by heading text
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

## Form Field IDs

### Marketing Fields (Edit Mode Only)
| Field | ID |
|-------|-----|
| Marketing Title | `#unit_marketing_title` |
| Marketing Description | `#unit_marketing_description` |
| Available Date | `#unit_available_on` |
| Listing Type | `#unit_unit_listing_type_listing_type` |

### Property Fields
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

### Unit Fields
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

### Lease Fields
| Field | ID |
|-------|-----|
| Move-In Date | `#future_tenant_expected_move_in` |
| Lease Start | `#lease_start_on` |
| Lease End | `#lease_end_on` |
| Monthly Charge Amount | `#lease_monthly_lease_charge_details_attributes_0_amount` |
| Monthly Charge GL | `#lease_monthly_lease_charge_details_attributes_0_gl_account_id` |
| Monthly Charge Desc | `#lease_monthly_lease_charge_details_attributes_0_description` |
| Monthly Charge Freq | `#lease_monthly_lease_charge_details_attributes_0_frequency` |

### Owner Fields
| Field | ID |
|-------|-----|
| First Name | `#owner_contact_info_attributes_first_name` |
| Last Name | `#owner_contact_info_attributes_last_name` |
| Phone | `#owner_contact_info_attributes_phone_numbers_attributes_0_number` |
| Email | `#owner_contact_info_attributes_emails_attributes_0_email_address` |
| Maintenance Notes | `#owner_maintenance_notes` |
| Email Owner Packet | `#owner_email_owner_packet` |

### Tenant Charge Fields
| Field | ID |
|-------|-----|
| Amount | `#tenant_invoice_form_amount` |
| GL Account | `#tenant_invoice_form_gl_account_id` |
| Description | `#tenant_invoice_form_description` |
| Move-In Date | `#tenant_invoice_form_move_in_date` |
| Posted On | `#tenant_invoice_form_posted_on` |
| Add Another | `#add-another` |

### Management Fee Fields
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

### Bank Account Fields
| Field | ID |
|-------|-----|
| Bank Account 1 | `#property_bank_account_associations_attributes_0_bank_account_id` |
| Bank Account 2 | `#property_bank_account_associations_attributes_1_bank_account_id` |

### Property List Fields
| Field | ID |
|-------|-----|
| Property List 1 | `#property_visible_property_list_memberships_attributes_0_property_list_id` |
| Property List 2 (Metro) | `#property_visible_property_list_memberships_attributes_1_property_list_id` |

### Lease Template Fields
| Field | ID |
|-------|-----|
| Move-In Lease | `#lease_settings_default_form_templates_default_move_in_lease_form_templates_attributes_0_remote_template_id` |
| Renewal Lease | `#lease_settings_default_form_templates_default_renewal_lease_form_templates_attributes_0_remote_template_id` |
| MTM Lease | `#lease_settings_default_form_templates_default_mtm_lease_form_templates_attributes_0_remote_template_id` |
| Renewal Notice | `#lease_settings_default_renewal_notice_template_id` |
| Lead Paint Addendum | `#lease_settings_default_form_templates_default_move_in_lease_form_templates_attributes_1_remote_template_id` |

---

## Common Buttons and Actions

### Save Button
```javascript
document.querySelector('#save_button').click();
```

### Continue Button
```javascript
document.querySelector('#continue_button').click();
```

### Add Another (Has Many Fields)
```javascript
// Single add button
document.querySelector('.js-has-many-fields-add.hmf-add').click();

// Multiple add buttons (get by index)
const addButtons = document.querySelectorAll('.js-has-many-fields-add.hmf-add');
addButtons[0].click(); // First add button
addButtons[6].click(); // 7th add button
```

### Post to Listings
```javascript
document.querySelector('.js-post-task.js-post-link').click();
```

---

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

---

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

---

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

### Duplicate Element
```javascript
const original = document.querySelector('#some_element');
const clone = original.cloneNode(true);
const target = document.querySelector('#target_location');
target.parentNode.insertBefore(clone, target.nextSibling);
```

### Scroll to Element
```javascript
const element = document.querySelector('#occupancy_monthly_charges_show');
element.scrollIntoView({ behavior: 'smooth' });
```

---

## Chrome Storage for Data Passing

AppFolio pages don't share state. Use Chrome storage to pass data:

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

---

## Property vs Unit Detection

Some pages handle both properties and units differently:

```javascript
let type;

// Try property first
try {
  document.querySelector('#sfr_rental_information_show');
  type = 'property';
} catch {
  type = 'unit';
}

// Use type in selectors
const editLink = document.querySelector(
  `#${type}_marketing_information_show > section > ... > a`
);
```

When switching between modes:
```javascript
if (type === 'property') {
  type = 'sfr'; // AppFolio uses 'sfr' internally for single-family
}
```

---

## Error Handling Pattern

Always wrap operations in try/catch:

```javascript
try {
  const element = document.querySelector('#some_element');
  if (!element) throw new Error('Element not found');

  element.value = 'test';
  console.log('MoveZen: Success');
} catch (error) {
  console.error('MoveZen: Error -', error.message);
}
```

---

## Complete Workflow Example

Filling marketing information from external data:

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

---

## Anti-Patterns (DON'T DO THIS)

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
```

---

## Quick Reference: The 5 Rules

1. **Check before act** - Always verify elements exist
2. **Poll don't wait** - Use intervals, not page load
3. **Dispatch events** - Dropdowns need change events
4. **Chain with delays** - setTimeout between operations
5. **Log everything** - console.log is your friend

---

*Document Version: 1.0*
*Created: January 2026*
*Organization: MoveZen Property Management*
