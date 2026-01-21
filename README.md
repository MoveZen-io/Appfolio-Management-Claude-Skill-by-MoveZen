# AppFolio Automation Skill for Claude Code

A comprehensive [Claude Code](https://claude.ai/code) skill for automating [AppFolio](https://www.appfolio.com/) property management software. Covers Chrome extensions, Playwright browser automation, and general automation strategies.

## What This Is

This skill provides Claude Code with deep knowledge of AppFolio's dynamic architecture, enabling it to help you build automation solutions using any technology stack - Chrome extensions, Playwright, Puppeteer, or future tools.

**AppFolio is 100% dynamic** - everything loads via AJAX, forms appear/disappear based on edit mode, selectors change, and nothing is static. This skill teaches Claude how to handle that reality.

## Installation

### As a Personal Skill (all your projects)

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/appfolio-automation

# Copy SKILL.md
cp SKILL.md ~/.claude/skills/appfolio-automation/
```

### As a Project Skill (single project)

```bash
# In your project root
mkdir -p .claude/skills/appfolio-automation
cp SKILL.md .claude/skills/appfolio-automation/
```

## What's Included

### Part 1: AppFolio Core Concepts
- Why AppFolio breaks automation
- View Mode vs Edit Mode explained
- URL patterns for page detection
- Section/DOM structure

### Part 2: Selector Strategy
- The Golden Rule: anchor to stable elements
- Selector priority order (roles → text → labels → CSS)
- Red flags (unstable selectors to avoid)
- Green flags (stable selectors to use)
- The stable anchor pattern

### Part 3: Chrome Extension Development
- Core principles (check, poll, dispatch, delay, log)
- Chrome storage for cross-page data
- Dropdown and checkbox handling
- DOM manipulation patterns
- Complete workflow examples

### Part 4: Playwright Browser Automation
- When to use Playwright vs extensions
- Setup and session persistence
- Semantic selector strategies
- Wait strategies for dynamic content
- Modal and iframe handling
- Error recovery patterns

### Part 5: API Integration
- AppFolio API status and limitations
- Scraping alternatives
- Future API considerations

### Part 6-10: Reference Material
- Complete field ID reference (100+ selectors)
- Common buttons and actions
- Testing and debugging strategies
- Anti-patterns to avoid
- Quick reference cards

## Key Concepts

### The 5 Rules (Chrome Extensions)

1. **Check before act** - Always verify elements exist
2. **Poll don't wait** - Use intervals, not page load events
3. **Dispatch events** - Dropdowns need change events
4. **Chain with delays** - setTimeout between operations
5. **Log everything** - console.log is your friend

### The 5 Rules (Playwright)

1. **Use semantic selectors** - roles, labels, text over CSS
2. **Anchor to stable elements** - headings, section titles
3. **Wait properly** - networkidle, waitForSelector
4. **Handle state** - verify edit mode, check login
5. **Recover from errors** - fallbacks, screenshots

### Selector Priority (All Tools)

1. Role/semantic (`getByRole`, `[role="button"]`)
2. Text content (`has-text`, `:contains`)
3. Label (`getByLabel`, `label + input`)
4. ARIA (`aria-label`)
5. Relative navigation (stable anchor + traverse)
6. CSS selectors (LAST RESORT)

## Example: Wait for Dynamic Element

```javascript
// Chrome Extension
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

// Playwright
await page.waitForSelector('#unit_marketing_title');
```

## Example: Stable Anchor Navigation

```javascript
// Chrome Extension
const editLink = findEditLinkByHeading('Marketing Information');
if (editLink) editLink.click();

// Playwright
const section = page.locator('h2:has-text("Marketing Information")');
await section.locator('..').locator('a.js-edit-block').click();
```

## Use Cases

- Auto-fill move-in forms
- Bulk update property information
- Streamline lease renewals
- Automate tenant charges
- Quick-post to listing sites
- Generate reports
- Scheduled background automation
- CI/CD integration testing

## Technology Recommendations

| Use Case | Recommended Tool |
|----------|------------------|
| User runs automation manually | Chrome Extension |
| Scheduled/background automation | Playwright |
| Complex multi-page workflows | Playwright |
| Quick DOM manipulation | Chrome Extension |
| Testing/CI integration | Playwright |
| Production automation service | Playwright |

## Contributing

PRs welcome! If you discover new field IDs, patterns, or strategies, please contribute them back.

## License

MIT

## About

Created by [MoveZen Property Management](https://movezen.com) - January 2026

---

**Keywords:** appfolio, property management, chrome extension, playwright, automation, claude code, skill, dom manipulation, ajax, dynamic forms, browser automation, web scraping
