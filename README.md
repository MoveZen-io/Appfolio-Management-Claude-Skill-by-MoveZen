# AppFolio Automation Skill for Claude Code

A comprehensive [Claude Code](https://claude.ai/code) skill for automating [AppFolio](https://www.appfolio.com/) property management software via Chrome extensions.

## What This Is

This skill provides Claude Code with deep knowledge of AppFolio's dynamic DOM structure, enabling it to help you build Chrome extensions that automate repetitive tasks in AppFolio.

**AppFolio is 100% dynamic** - everything loads via AJAX, forms appear/disappear based on edit mode, and nothing is static. This skill teaches Claude how to handle that.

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

- **Core Principles** - The 5 rules for working with AppFolio's dynamic UI
- **Page Detection** - URL patterns for all major AppFolio pages
- **Section Structure** - How AppFolio organizes its DOM
- **Form Field IDs** - Complete reference of input field selectors
- **DOM Patterns** - Polling, event dispatching, error handling
- **Chrome Storage** - Passing data between pages
- **Workflow Examples** - Complete working code samples
- **Debugging Guide** - Checklist for when things break

## Key Concepts

### The 5 Rules

1. **Check before act** - Always verify elements exist
2. **Poll don't wait** - Use intervals, not page load events
3. **Dispatch events** - Dropdowns need change events
4. **Chain with delays** - setTimeout between operations
5. **Log everything** - console.log is your friend

### Example: Wait for Dynamic Element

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
```

## Use Cases

- Auto-fill move-in forms
- Bulk update property information
- Streamline lease renewals
- Automate tenant charges
- Quick-post to listing sites
- Generate reports

## Contributing

PRs welcome! If you discover new field IDs or patterns, please contribute them back.

## License

MIT

## About

Created by [MoveZen Property Management](https://movezen.com) - January 2026

---

**Keywords:** appfolio, property management, chrome extension, automation, claude code, skill, dom manipulation, ajax, dynamic forms
