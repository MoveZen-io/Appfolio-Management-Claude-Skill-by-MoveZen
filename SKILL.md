---
name: appfolio-automation
description: Browser automation for AppFolio property management software. Use when automating tasks in AppFolio including filling forms, editing listings, managing tenants, processing applications, or any DOM manipulation within the AppFolio web interface. Critical for understanding AppFolio's 100% dynamic AJAX architecture where standard page load events fail and polling is required.
---

# AppFolio Automation Skill by MoveZen

## Critical Architecture Warning

**AppFolio is 100% dynamic. Everything loads via AJAX. Nothing is static.**

AppFolio behavior:
- Loads form fields dynamically when Edit is clicked
- Does NOT navigate to new pages; content appears in place
- Has View Mode and Edit Mode; fields only exist in Edit Mode
- Changes DOM structure frequently
- Uses complex nested selectors

## The 5 Core Rules

1. **Check before act**: Always verify elements exist before interaction
2. **Poll don't wait**: Use intervals, not page load events
3. **Dispatch events**: Dropdowns need change events fired
4. **Chain with delays**: setTimeout between operations
5. **Log everything**: console.log for debugging

## Quick Reference

### Polling Pattern (Required)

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
      console.error(`Timeout: ${selector}`);
    }
  }, 200);
}
```

### Dropdown Handling (Required)

```javascript
const select = document.querySelector('#property_property_type');
select.value = 'Single-Family';
select.dispatchEvent(new Event('change', { bubbles: true }));
```

### Sequential Operations

```javascript
editLink.click();
setTimeout(() => {
  document.querySelector('#field1').value = 'value1';
  setTimeout(() => {
    document.querySelector('#save_button').click();
  }, 500);
}, 500);
```

## Reference Files

- **Field IDs**: See `references/field-ids.md` for complete list of form field IDs by section
- **Section IDs**: See `references/section-structure.md` for DOM structure patterns
- **URL Patterns**: See `references/url-patterns.md` for page detection regex
- **GL Codes**: See `references/gl-codes.md` for MoveZen-specific accounting codes
- **Anti-Patterns**: See `references/anti-patterns.md` for common mistakes to avoid

## Timing Guidelines

| Operation | Delay |
|-----------|-------|
| After click edit | Poll 200ms, max 30 attempts |
| Between field fills | 0ms (immediate) |
| Before save click | 500ms |
| Between section edits | 500-1000ms |
| Complex multi-step | 1000-1500ms |
