# AppFolio Management Claude Skill by MoveZen

A Claude AI skill for automating AppFolio property management software. Built by [MoveZen Property Management](https://movezen360.com), an Inc. 5000 award-winning property management company.

## Why This Skill Exists

AppFolio is 100% dynamic. Everything loads via AJAX. Standard automation approaches fail because:

- Form fields only exist in Edit Mode (not View Mode)
- Content loads dynamically without page navigation
- Page load events fire before content is ready
- Dropdowns require change events to register values

This skill teaches Claude the patterns required to reliably automate AppFolio.

## Installation

### Claude.ai / Claude Code

Upload the skill folder or install from this repository.

### Manual Installation

1. Clone this repo
2. Place in your Claude skills directory
3. Claude will automatically detect and use it for AppFolio automation tasks

## The 5 Core Rules

1. **Check before act**: Always verify elements exist before interaction
2. **Poll don't wait**: Use intervals, not page load events
3. **Dispatch events**: Dropdowns need change events fired
4. **Chain with delays**: setTimeout between operations
5. **Log everything**: console.log for debugging

## Quick Reference

### Polling Pattern (Required for all AppFolio automation)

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

### Dropdown Handling

```javascript
const select = document.querySelector('#property_property_type');
select.value = 'Single-Family';
select.dispatchEvent(new Event('change', { bubbles: true }));
```

## Included References

| File | Contents |
|------|----------|
| `references/field-ids.md` | 60+ form field IDs organized by section |
| `references/section-structure.md` | DOM patterns and edit link finding |
| `references/url-patterns.md` | Page detection regex patterns |
| `references/gl-codes.md` | MoveZen GL account codes for move-in charges |
| `references/anti-patterns.md` | Common mistakes and debugging checklist |

## About MoveZen

MoveZen Property Management is a family-owned, bootstrapped company founded in 2006. We're the leading non-franchise single-family property management group on the East Coast, recognized on the Inc. 5000 list of fastest-growing private companies.

- **Website**: [movezen360.com](https://movezen360.com)
- **Inc. 5000 Regional Rank**: #119 Mid-Atlantic (2024)
- **Coverage**: NC, SC, VA

## License

MIT License - Feel free to use and modify for your own AppFolio automation needs.

## Contributing

Found a new field ID or pattern? PRs welcome!
