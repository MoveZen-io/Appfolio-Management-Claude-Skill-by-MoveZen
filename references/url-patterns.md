# AppFolio URL Patterns

## Page Detection

Use regex to detect which AppFolio page you're on:

```javascript
const url = location.href;

// Rental Applications
if (url.match(/rental_applications/)) {
  // Application list or detail page
}

// Specific Application
if (url.match(/rental_applications\/(\d+)/)) {
  const appId = url.match(/rental_applications\/(\d+)/)[1];
}

// Occupancy/Tenant Page
if (url.match(/https:\/\/[^\/]+\.appfolio\.com\/occupancies\/(\d+)/)) {
  const occupancyId = url.match(/occupancies\/(\d+)/)[1];
}

// Property Page
if (url.match(/https:\/\/[^\/]+\.appfolio\.com\/properties\/(\d+)/)) {
  const propertyId = url.match(/properties\/(\d+)/)[1];
}

// Unit Page
if (url.match(/https:\/\/[^\/]+\.appfolio\.com\/units\/(\d+)/)) {
  const unitId = url.match(/units\/(\d+)/)[1];
}

// Owner Page
if (url.match(/https:\/\/[^\/]+\.appfolio\.com\/owners\/(\d+)/)) {
  const ownerId = url.match(/owners\/(\d+)/)[1];
}

// New Owner Form
if (url.match(/\/owners\/new/)) {
  // Creating new owner
}

// Move-In Flow
if (url.match(/move_in_flow/)) {
  // Multi-step move-in wizard
}

// Accounting/Charges
if (url.match(/accounting/)) {
  // Financial pages
}

// Listings (Marketing)
if (url.match(/listings/)) {
  // Public listing pages
}

// Vendor Page
if (url.match(/vendors\/(\d+)/)) {
  const vendorId = url.match(/vendors\/(\d+)/)[1];
}

// Work Order
if (url.match(/work_orders\/(\d+)/)) {
  const workOrderId = url.match(/work_orders\/(\d+)/)[1];
}
```

## Common URL Structures

### Base Pattern
```
https://{company}.appfolio.com/{resource}/{id}
```

### Resource Types

| Resource | URL Pattern | Example |
|----------|-------------|---------|
| Properties | `/properties/{id}` | `/properties/12345` |
| Units | `/units/{id}` | `/units/67890` |
| Occupancies | `/occupancies/{id}` | `/occupancies/11111` |
| Owners | `/owners/{id}` | `/owners/22222` |
| Tenants | `/tenants/{id}` | `/tenants/33333` |
| Vendors | `/vendors/{id}` | `/vendors/44444` |
| Work Orders | `/work_orders/{id}` | `/work_orders/55555` |
| Applications | `/rental_applications/{id}` | `/rental_applications/66666` |
| Leases | `/leases/{id}` | `/leases/77777` |

### Special Pages

| Page | URL Pattern |
|------|-------------|
| Dashboard | `/dashboard` |
| Reports | `/reports` |
| New Owner | `/owners/new` |
| New Property | `/properties/new` |
| Move-In Flow | `/move_in_flow?occupancy_id={id}` |
| Bulk Actions | `/bulk_actions` |

## URL-Based Routing in Extensions

```javascript
// Chrome extension content script matching
// In manifest.json:
{
  "content_scripts": [{
    "matches": [
      "https://*.appfolio.com/properties/*",
      "https://*.appfolio.com/units/*",
      "https://*.appfolio.com/occupancies/*"
    ],
    "js": ["content.js"]
  }]
}

// In content script:
function detectPageType() {
  const url = location.href;
  
  if (url.includes('/properties/')) return 'property';
  if (url.includes('/units/')) return 'unit';
  if (url.includes('/occupancies/')) return 'occupancy';
  if (url.includes('/owners/')) return 'owner';
  if (url.includes('/rental_applications/')) return 'application';
  if (url.includes('/move_in_flow')) return 'move_in';
  
  return 'unknown';
}

const pageType = detectPageType();
console.log('MoveZen: Page type:', pageType);
```

## Extracting IDs from URL

```javascript
function extractIdFromUrl(url = location.href) {
  const match = url.match(/\/(properties|units|occupancies|owners|tenants|vendors|work_orders|rental_applications|leases)\/(\d+)/);
  if (match) {
    return {
      type: match[1],
      id: match[2]
    };
  }
  return null;
}

// Usage
const { type, id } = extractIdFromUrl();
console.log(`Resource: ${type}, ID: ${id}`);
```
