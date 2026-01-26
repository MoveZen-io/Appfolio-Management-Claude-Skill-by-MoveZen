# AppFolio Automation Anti-Patterns

## What NOT To Do

### 1. Assuming Fields Exist

```javascript
// ❌ WRONG - Will crash if field doesn't exist
document.querySelector('#unit_marketing_title').value = 'Test';

// ✅ RIGHT - Check first
const field = document.querySelector('#unit_marketing_title');
if (field) {
  field.value = 'Test';
} else {
  console.error('Field not found');
}
```

### 2. Using Page Load Events

```javascript
// ❌ WRONG - Fields load via AJAX, not with page
window.onload = () => {
  fillFields();
};

document.addEventListener('DOMContentLoaded', () => {
  fillFields();
});

// ✅ RIGHT - Poll for elements
function waitForElement(selector, callback) {
  const poll = setInterval(() => {
    const el = document.querySelector(selector);
    if (el) {
      clearInterval(poll);
      callback(el);
    }
  }, 200);
}
```

### 3. Setting Dropdowns Without Events

```javascript
// ❌ WRONG - AppFolio won't see the change
const select = document.querySelector('#property_property_type');
select.value = 'Single-Family';

// ✅ RIGHT - Dispatch change event
const select = document.querySelector('#property_property_type');
select.value = 'Single-Family';
select.dispatchEvent(new Event('change', { bubbles: true }));
```

### 4. Chaining Without Delays

```javascript
// ❌ WRONG - Operations happen before DOM updates
editLink.click();
document.querySelector('#field').value = 'x';  // Field doesn't exist yet
saveButton.click();  // Nothing to save

// ✅ RIGHT - Wait between operations
editLink.click();
setTimeout(() => {
  waitForElement('#field', (field) => {
    field.value = 'x';
    setTimeout(() => {
      document.querySelector('#save_button').click();
    }, 500);
  });
}, 500);
```

### 5. No Error Handling

```javascript
// ❌ WRONG - Silent failures
document.querySelector('#field').value = 'x';

// ✅ RIGHT - Handle missing elements
const field = document.querySelector('#field');
if (!field) {
  console.error('MoveZen: #field not found');
  return;
}
field.value = 'x';
console.log('MoveZen: Field set to', field.value);
```

### 6. No Logging

```javascript
// ❌ WRONG - No visibility into what's happening
function fillForm(data) {
  document.querySelector('#title').value = data.title;
  document.querySelector('#desc').value = data.desc;
}

// ✅ RIGHT - Log everything
function fillForm(data) {
  console.log('MoveZen: Starting form fill', data);
  
  const title = document.querySelector('#title');
  console.log('MoveZen: Title field found:', !!title);
  if (title) {
    title.value = data.title;
    console.log('MoveZen: Title set to:', title.value);
  }
  
  const desc = document.querySelector('#desc');
  console.log('MoveZen: Desc field found:', !!desc);
  if (desc) {
    desc.value = data.desc;
    console.log('MoveZen: Desc set to:', desc.value);
  }
}
```

### 7. Hardcoding Property vs Unit

```javascript
// ❌ WRONG - Breaks on unit pages
const title = document.querySelector('#property_marketing_title');

// ✅ RIGHT - Detect context
const prefix = location.href.includes('/units/') ? 'unit' : 'property';
const title = document.querySelector(`#${prefix}_marketing_title`);
```

### 8. Ignoring Edit Mode Requirement

```javascript
// ❌ WRONG - Fields only exist in edit mode
const title = document.querySelector('#unit_marketing_title');
title.value = 'Test';  // null error - field doesn't exist in view mode

// ✅ RIGHT - Enter edit mode first
const section = document.querySelector('#unit_marketing_information_show');
const editLink = section.querySelector('a.js-edit-block');
editLink.click();

waitForElement('#unit_marketing_title', (title) => {
  title.value = 'Test';
});
```

### 9. Using Fixed Timeouts Instead of Polling

```javascript
// ❌ WRONG - Arbitrary wait, might be too short or too long
editLink.click();
setTimeout(() => {
  document.querySelector('#field').value = 'x';
}, 2000);

// ✅ RIGHT - Poll until ready
editLink.click();
waitForElement('#field', (field) => {
  field.value = 'x';
});
```

### 10. Not Handling Dynamic Add/Remove

```javascript
// ❌ WRONG - Assumes charge lines exist
document.querySelector('#move_in_charge_3_amount').value = '150';

// ✅ RIGHT - Add lines if needed
function ensureChargeLine(lineNumber) {
  const field = document.querySelector(`#move_in_charge_${lineNumber}_amount`);
  if (!field) {
    const addBtn = document.querySelector('.js-add-charge');
    addBtn.click();
    return new Promise(resolve => {
      waitForElement(`#move_in_charge_${lineNumber}_amount`, resolve);
    });
  }
  return Promise.resolve(field);
}
```

## Debugging Checklist

When automation fails, check:

1. ☐ Console for JavaScript errors
2. ☐ Is the element selector correct?
3. ☐ Are you in Edit mode (not View mode)?
4. ☐ Did you wait for AJAX to complete?
5. ☐ Did you dispatch change events for dropdowns?
6. ☐ Is the URL pattern matching the expected page?
7. ☐ Are there timing issues (try longer delays)?
8. ☐ Did AppFolio change their DOM structure?
9. ☐ Is chrome.storage passing data correctly?
10. ☐ Test the selector manually in browser console first
