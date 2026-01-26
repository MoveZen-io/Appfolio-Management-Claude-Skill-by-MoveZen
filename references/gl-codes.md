# MoveZen GL Account Codes

## Common Move-In Charges

| GL Code | Description | Typical Use |
|---------|-------------|-------------|
| 5 | Security Deposit | Standard deposit, usually equal to one month rent |
| 15 | Rent Income | Prorated or first month rent |
| 17 | Last Month Rent | When collecting last month upfront |
| 92 | Second to Last Month | For extended prepayment requirements |
| 95 | Pet Fee | Non-refundable pet fee |
| 107 | Filter Change | HVAC filter fee |
| 111 | Move-In Processing | Administrative processing fee |

## Setting GL Account in Move-In Flow

```javascript
// GL accounts are in dropdown selects
function setGLAccount(chargeNumber, glCode) {
  const select = document.querySelector(`#move_in_charge_${chargeNumber}_gl_account_id`);
  if (select) {
    select.value = glCode;
    select.dispatchEvent(new Event('change', { bubbles: true }));
  }
}

// Set amount for charge
function setChargeAmount(chargeNumber, amount) {
  const input = document.querySelector(`#move_in_charge_${chargeNumber}_amount`);
  if (input) {
    input.value = amount;
    input.dispatchEvent(new Event('input', { bubbles: true }));
  }
}

// Example: Standard move-in charges
setGLAccount(1, '5');    // Security Deposit
setChargeAmount(1, '1500');

setGLAccount(2, '15');   // Rent Income
setChargeAmount(2, '1500');

setGLAccount(3, '111');  // Move-In Processing
setChargeAmount(3, '150');
```

## Automation Pattern: Complete Move-In Charges

```javascript
function setupMoveInCharges(charges) {
  // charges = [{gl: '5', amount: '1500'}, {gl: '15', amount: '1500'}, ...]
  
  let index = 0;
  
  function processNextCharge() {
    if (index >= charges.length) {
      console.log('MoveZen: All charges set');
      return;
    }
    
    const charge = charges[index];
    const chargeNum = index + 1;
    
    // Check if charge line exists
    const glSelect = document.querySelector(`#move_in_charge_${chargeNum}_gl_account_id`);
    
    if (!glSelect) {
      // Need to add a new charge line
      const addBtn = document.querySelector('.js-add-charge, [data-action="add-charge"]');
      if (addBtn) {
        addBtn.click();
        // Wait for new line to appear then retry
        setTimeout(processNextCharge, 300);
        return;
      }
    }
    
    // Set GL and amount
    setGLAccount(chargeNum, charge.gl);
    setTimeout(() => {
      setChargeAmount(chargeNum, charge.amount);
      index++;
      setTimeout(processNextCharge, 200);
    }, 100);
  }
  
  processNextCharge();
}

// Usage
setupMoveInCharges([
  { gl: '5', amount: '1500' },   // Security Deposit
  { gl: '15', amount: '1500' },  // Rent
  { gl: '111', amount: '150' },  // Processing Fee
  { gl: '95', amount: '300' }    // Pet Fee
]);
```

## Finding GL Code Values in Dropdown

```javascript
// List all GL account options
function listGLAccounts(chargeNumber = 1) {
  const select = document.querySelector(`#move_in_charge_${chargeNumber}_gl_account_id`);
  if (!select) {
    console.error('GL dropdown not found');
    return;
  }
  
  const options = Array.from(select.options);
  options.forEach(opt => {
    console.log(`Code: ${opt.value}, Name: ${opt.text}`);
  });
}
```
