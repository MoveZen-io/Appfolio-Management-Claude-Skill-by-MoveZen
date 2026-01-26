# AppFolio Form Field IDs

## Marketing Information (Unit)

| Field | ID |
|-------|-----|
| Marketing Title | `#unit_marketing_title` |
| Marketing Description | `#unit_marketing_description` |
| Virtual Tour URL | `#unit_virtual_tour_url` |
| Available Date | `#unit_available_on` |

## Marketing Information (SFR/Property)

| Field | ID |
|-------|-----|
| Marketing Title | `#property_marketing_title` |
| Marketing Description | `#property_marketing_description` |
| Virtual Tour URL | `#property_virtual_tour_url` |
| Available Date | `#property_available_on` |

## Rental Information (Unit)

| Field | ID |
|-------|-----|
| Market Rent | `#unit_market_rent` |
| Security Deposit | `#unit_security_deposit` |
| Pet Deposit | `#unit_pet_deposit` |
| Pet Rent | `#unit_pet_rent` |

## Rental Information (SFR/Property)

| Field | ID |
|-------|-----|
| Market Rent | `#property_market_rent` |
| Security Deposit | `#property_security_deposit` |
| Pet Deposit | `#property_pet_deposit` |
| Pet Rent | `#property_pet_rent` |

## Property Information

| Field | ID |
|-------|-----|
| Property Type | `#property_property_type` |
| Year Built | `#property_year_built` |
| Square Footage | `#property_square_footage` |
| Bedrooms | `#property_bedrooms` |
| Bathrooms | `#property_bathrooms` |
| Parking Spaces | `#property_parking_spaces` |
| Lot Size | `#property_lot_size` |

## Address Fields

| Field | ID |
|-------|-----|
| Street Address | `#property_address_address1` |
| Address Line 2 | `#property_address_address2` |
| City | `#property_address_city` |
| State | `#property_address_state` |
| Zip | `#property_address_postal_code` |

## Lease/Occupancy

| Field | ID |
|-------|-----|
| Lease Start | `#occupancy_lease_start_date` |
| Lease End | `#occupancy_lease_end_date` |
| Move In Date | `#occupancy_move_in_date` |
| Move Out Date | `#occupancy_move_out_date` |
| Monthly Rent | `#occupancy_rent` |

## Tenant Information

| Field | ID |
|-------|-----|
| First Name | `#tenant_first_name` |
| Last Name | `#tenant_last_name` |
| Email | `#tenant_email` |
| Phone | `#tenant_phone` |
| SSN | `#tenant_ssn` |
| Date of Birth | `#tenant_date_of_birth` |

## Owner Information

| Field | ID |
|-------|-----|
| First Name | `#owner_first_name` |
| Last Name | `#owner_last_name` |
| Company Name | `#owner_company_name` |
| Email | `#owner_email` |
| Phone | `#owner_phone` |

## Rental Application

| Field | ID |
|-------|-----|
| Desired Move In | `#rental_application_desired_move_in_date` |
| Desired Lease Term | `#rental_application_desired_lease_term` |
| Monthly Income | `#rental_application_monthly_income` |

## Move-In Charges (GL Account Dropdowns)

| Field | ID |
|-------|-----|
| Charge 1 GL | `#move_in_charge_1_gl_account_id` |
| Charge 1 Amount | `#move_in_charge_1_amount` |
| Charge 2 GL | `#move_in_charge_2_gl_account_id` |
| Charge 2 Amount | `#move_in_charge_2_amount` |
| Charge 3 GL | `#move_in_charge_3_gl_account_id` |
| Charge 3 Amount | `#move_in_charge_3_amount` |

## Common Buttons

| Button | Selector |
|--------|----------|
| Save | `#save_button` |
| Cancel | `#cancel_button` or `.js-cancel` |
| Edit Link | `a.js-edit-block` |
| Add Charge | `.js-add-charge` or `[data-action="add-charge"]` |
| Remove Charge | `.js-remove-charge` |
| Submit Application | `#submit_application` |

## Detection: Property vs Unit

```javascript
// Check URL or DOM for context
const isUnit = location.href.includes('/units/') || 
               document.querySelector('#unit_marketing_title');
const isProperty = location.href.includes('/properties/') || 
                   document.querySelector('#property_marketing_title');

// Use appropriate prefix
const prefix = isUnit ? 'unit' : 'property';
const titleField = document.querySelector(`#${prefix}_marketing_title`);
```
