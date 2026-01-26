# AppFolio Section Structure

## Section DOM Pattern

AppFolio sections follow this consistent pattern:

```
#section_name_show
  └── section
        ├── div.card-header
        │     ├── div.d-inline-flex.align-items-center
        │     │     └── h2 (section title)
        │     └── div.d-inline-flex.hide_on_print
        │           └── a.js-edit-block (edit link)
        └── div.card-body (content)
```

## Common Section IDs

### Property Page

| Section | ID |
|---------|-----|
| Property Information | `#property_information_show` |
| Rental Information (SFR) | `#sfr_rental_information_show` |
| Marketing Information (SFR) | `#sfr_marketing_information_show` |
| Maintenance | `#property_maintenance_show` |
| Keys Information | `#keys_information_show` |
| Insurance | `#property_insurance_show` |
| Owner Information | `#property_owner_show` |

### Unit Page

| Section | ID |
|---------|-----|
| Unit Information | `#unit_information_show` |
| Rental Information (Unit) | `#unit_rental_information_show` |
| Marketing Information (Unit) | `#unit_marketing_information_show` |

### Occupancy/Tenant Page

| Section | ID |
|---------|-----|
| Lease Information | `#occupancy_lease_show` |
| Monthly Charges | `#occupancy_monthly_charges_show` |
| Tenant Status | `#tenant_status_show` |
| Occupancy Summary | `#js-occupancy-summary` |
| Upcoming Activities | `#upcoming_activities` |

### Owner Page

| Section | ID |
|---------|-----|
| Owner Information | `#owner_information_show` |
| Payment Settings | `#owner_payment_settings_show` |
| Tax Information | `#owner_tax_information_show` |

## Finding Edit Links

### Method 1: By Section ID

```javascript
const section = document.querySelector('#property_information_show');
const editLink = section.querySelector('a.js-edit-block');
editLink.click();
```

### Method 2: By Section Heading Text

```javascript
// Find section by its h2 heading text
function findSectionByHeading(headingText) {
  const headings = document.querySelectorAll('section h2');
  for (const h2 of headings) {
    if (h2.textContent.trim().includes(headingText)) {
      const section = h2.closest('section');
      return section.querySelector('a.js-edit-block');
    }
  }
  return null;
}

// Usage
const editLink = findSectionByHeading('Marketing Information');
if (editLink) editLink.click();
```

### Method 3: XPath for Complex Cases

```javascript
// Find edit link via XPath when ID patterns fail
function findEditByXPath(xpath) {
  return document.evaluate(
    xpath,
    document,
    null,
    XPathResult.FIRST_ORDERED_NODE_TYPE,
    null
  ).singleNodeValue;
}

// Example: Find edit link near specific text
const editLink = findEditByXPath(
  "//h2[contains(text(),'Marketing')]/ancestor::div[contains(@class,'card-header')]//a[contains(@class,'js-edit-block')]"
);
```

## View Mode vs Edit Mode

### Detecting Current Mode

```javascript
// In View Mode: Fields don't exist, edit link visible
const inViewMode = document.querySelector('a.js-edit-block') !== null;

// In Edit Mode: Form fields exist, save button visible
const inEditMode = document.querySelector('#save_button') !== null;
```

### Switching to Edit Mode

```javascript
function enterEditMode(sectionId, callback) {
  const section = document.querySelector(sectionId);
  if (!section) {
    console.error('Section not found:', sectionId);
    return;
  }
  
  const editLink = section.querySelector('a.js-edit-block');
  if (!editLink) {
    // Already in edit mode or no edit available
    callback();
    return;
  }
  
  editLink.click();
  
  // Poll for form fields to appear
  let attempts = 0;
  const poll = setInterval(() => {
    attempts++;
    if (document.querySelector('#save_button')) {
      clearInterval(poll);
      callback();
    } else if (attempts >= 30) {
      clearInterval(poll);
      console.error('Timeout waiting for edit mode');
    }
  }, 200);
}
```

## Section Loading Indicators

AppFolio shows loading states. Wait for them to complete:

```javascript
function waitForSectionLoad(callback) {
  const poll = setInterval(() => {
    const spinner = document.querySelector('.loading-spinner, .js-loading');
    if (!spinner) {
      clearInterval(poll);
      callback();
    }
  }, 100);
}
```
