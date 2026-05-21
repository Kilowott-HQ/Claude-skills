# Forms — UX, Quality & CRO Review Checklist

This reference covers form quality from a user experience and conversion
perspective. Load this file when reviewing any code that contains forms:
contact forms, booking forms, checkout forms, registration forms, newsletter
signups, or any `<form>` element in a theme or plugin.

**Companion to:** `deployment-checklist.md` (form field IDs, nonces, SMTP)
and `accessibility.md` (labels, ARIA, focus). This file focuses on the
UX and business impact layer.

---

## Kilowott Form Standard

This is the internal benchmark for form quality. Every form reviewed
must be checked against this standard.

---

### 1. Placeholder Copy Quality

Placeholders must be **example values** — never the field label repeated.

| Field | Correct placeholder | Wrong |
|-------|---------------------|-------|
| Name / Full name | `e.g. John Smith` | `Name` / `Full Name` |
| First name | `e.g. John` | `First Name` |
| Email | `e.g. hello@company.com` | `Email` / `Email Address` |
| Phone | `e.g. +47 900 00 000` | `Phone Number` |
| Company | `e.g. Acme AS` | `Company Name` |
| Message / Inquiry | `Tell us about your project...` | `Message` |
| Subject | `e.g. Booking inquiry for June` | `Subject` |

**Norwegian equivalents:**
| Field | Correct placeholder |
|-------|---------------------|
| Navn | `f.eks. Ola Nordmann` |
| E-post | `f.eks. ola@firma.no` |
| Telefon | `f.eks. +47 900 00 000` |
| Firma | `f.eks. Acme AS` |
| Melding | `Fortell oss om prosjektet ditt...` |

**Rule:** If the placeholder could be swapped with the label and nothing
changes — it's wrong. Flag as MEDIUM.

**Severity:** MEDIUM per field. If 3+ fields in the same form violate this,
flag the form itself as HIGH (pattern of low quality).

**In code review, check:**
```php
// WRONG — placeholder matches label
<input type="text" name="company" placeholder="Company Name">

// CORRECT — placeholder is an example
<input type="text" name="company" placeholder="e.g. Acme AS">
```

---

### 2. Required Field Indicators

- [ ] All required fields have a visible `*` marker on the label
- [ ] A legend appears near the form: "Fields marked * are required"
- [ ] HTML `required` attribute is set on required inputs
- [ ] `aria-required="true"` is set for accessibility
- [ ] Never rely on HTML5 validation alone — always add visible indicators

**Severity:** MEDIUM if indicators missing.

**In code review, check for `required` without visual `*`:**
```php
// WRONG — required but no visual indicator
<input type="text" name="email" required>
<label for="email">Email</label>

// CORRECT — required with visual indicator and ARIA
<label for="email">Email <span class="required">*</span></label>
<input type="text" name="email" required aria-required="true">
```

---

### 3. Placeholder Contrast (WCAG AA)

- [ ] Placeholder text colour is at least #767676 on white backgrounds
- [ ] Contrast ratio meets WCAG AA 4.5:1 minimum
- [ ] Placeholder is not the same colour as regular input text (causes confusion)

**Severity:** HIGH if contrast ratio < 3:1. MEDIUM if between 3:1 and 4.5:1.

**In code review, check CSS:**
```css
/* WRONG — fails WCAG AA */
::placeholder { color: #bbb; }  /* 2.8:1 on white */
::placeholder { color: #ccc; }  /* 1.6:1 on white */

/* CORRECT */
::placeholder { color: #767676; }  /* 4.5:1 on white */
```

---

### 4. Focus States

- [ ] Input focus shows brand primary colour border (not browser default blue)
- [ ] Focus border is 2px solid minimum
- [ ] Focus state is visible and distinct from hover state
- [ ] No `outline: none` without a replacement focus indicator

**Severity:** LOW for default blue. HIGH if `outline: none` with no replacement.

**In code review, check:**
```css
/* WRONG — removes focus with no replacement */
input:focus { outline: none; }

/* CORRECT — branded focus state */
input:focus {
  outline: none;
  border-color: var(--brand-primary);
  box-shadow: 0 0 0 2px var(--brand-primary-light);
}
```

---

### 5. Error & Validation States

- [ ] Error state uses red (#D32F2F or brand equivalent)
- [ ] Error messages appear inline below the field (not just at form top)
- [ ] Error messages are specific ("Please enter a valid email" not "Invalid field")
- [ ] Error messages use `role="alert"` or `aria-live="polite"` for screen readers
- [ ] Error fields are linked via `aria-describedby` to their error message
- [ ] Submitting empty required fields shows visible validation feedback
- [ ] Success state uses green with clear confirmation message

**Severity:** MEDIUM if validation feedback missing. HIGH if form submits
silently with invalid data.

---

### 6. CRO / Conversion Issues

These directly impact client revenue. Flag with HIGH severity.

#### 6a. Generic Contact Routing

- [ ] NOT all booking/enquiry CTAs pointing to a single `/contact` page
- [ ] Each CTA includes source attribution: `?source=page-name`
- [ ] Ideally: embedded contextual form per page (no redirect)

**In code review, check:**
```php
// WRONG — no attribution, no way to track which page drives conversions
<a href="/contact">Book Now</a>

// CORRECT — source tracking
<a href="/contact?source=hiking-tours">Book Now</a>

// BEST — embedded form with hidden source field
<form action="...">
  <input type="hidden" name="source" value="hiking-tours">
  <!-- form fields -->
</form>
```

**Severity:** HIGH. The client cannot measure conversion sources.

#### 6b. Context Around Forms

- [ ] Form has a clear headline ("Book your experience", not "Fill this form")
- [ ] Trust signals present (response time, "no obligation", review count)
- [ ] Alternative contact visible (phone, email) where appropriate
- [ ] For booking forms: hidden field pre-populated with what the user came to book

**Severity:** LOW for missing trust signals. MEDIUM for no headline.

---

### 7. GDPR / Consent Checkboxes

- [ ] Consent checkboxes are NOT pre-checked (violates GDPR Article 7)
- [ ] Consent label links to Privacy Policy and/or Terms page
- [ ] Marketing consent is separate from terms acceptance
- [ ] Consent language is clear and specific

**Severity:** HIGH if pre-checked. MEDIUM if no link to policy.

**In code review, check:**
```php
// WRONG — pre-checked consent (GDPR violation)
<input type="checkbox" name="consent" checked>

// WRONG — no link to policy
<label>I agree to the terms</label>

// CORRECT
<input type="checkbox" name="consent" id="consent">
<label for="consent">
  I agree to the <a href="/privacy-policy">Privacy Policy</a>
  and <a href="/terms">Terms of Service</a>
</label>
```

---

### 8. Autocomplete Attributes

- [ ] Common fields have `autocomplete` attribute for browser autofill
- [ ] Autocomplete values match field purpose

| Field | Expected autocomplete |
|-------|----------------------|
| Name | `autocomplete="name"` |
| First name | `autocomplete="given-name"` |
| Last name | `autocomplete="family-name"` |
| Email | `autocomplete="email"` |
| Phone | `autocomplete="tel"` |
| Company | `autocomplete="organization"` |
| Address | `autocomplete="street-address"` |
| City | `autocomplete="address-level2"` |
| Postal code | `autocomplete="postal-code"` |
| Country | `autocomplete="country-name"` |

**Severity:** LOW. But adds up — missing autocomplete increases mobile
friction by 30-40%.

---

### 9. Mobile Form UX

- [ ] CTA button text does not wrap to a second line at 375px viewport
- [ ] Form fields don't overflow horizontally on mobile
- [ ] Touch targets are at least 44x44px
- [ ] Long forms have a visible/sticky submit button

**In code review, check CSS:**
```css
/* WRONG — button text will wrap on mobile */
.submit-btn { width: auto; white-space: normal; }

/* CORRECT — prevent wrapping */
.submit-btn {
  white-space: nowrap;
  width: 100%;
  min-height: 44px;
}
```

**Severity:** MEDIUM for wrapping. MINOR for touch targets.

---

### 10. Date Field Localization

- [ ] Norwegian sites use `dd.mm.yyyy` format (not US `mm/dd/yyyy`)
- [ ] Date placeholder clarifies format if using text input
- [ ] Consider native `<input type="date">` with locale support

**Severity:** MEDIUM on Norwegian/European sites.

---

### 11. Language Consistency

- [ ] All labels in a form are in the same language
- [ ] All placeholders match the label language
- [ ] Norwegian labels use Norwegian placeholders (use "f.eks." not "e.g.")
- [ ] Validation error messages match the form language

**Severity:** MEDIUM for mixed languages within one form.

---

### 12. Dropdown / Select Fields

- [ ] Default option is contextual: "Select your department..." (not empty)
- [ ] Default option is disabled so it can't be submitted
- [ ] Binary choices use radio buttons, not dropdowns
- [ ] All option text is visible (not cut off on mobile)

**Severity:** LOW for generic defaults.

---

## Code Review Checklist — Summary

When reviewing form code, run through this checklist:

```
Form Quality Review — [form name / file]

Placeholders:
  [ ] All placeholders are example values (not label copies)
  [ ] Norwegian forms use Norwegian examples

Required Fields:
  [ ] Visual * indicators on all required fields
  [ ] Legend explaining * present
  [ ] aria-required="true" set

Styling:
  [ ] Placeholder contrast >= 4.5:1
  [ ] Focus state branded (not default blue)
  [ ] Error state with inline messages
  [ ] Error linked via aria-describedby

CRO:
  [ ] CTAs have source attribution
  [ ] Form has headline and trust signals
  [ ] No generic /contact redirect pattern

Compliance:
  [ ] Consent checkboxes unchecked by default
  [ ] Consent labels link to policy pages
  [ ] Autocomplete attributes on common fields

Mobile:
  [ ] CTA text doesn't wrap at 375px
  [ ] Touch targets >= 44px
  [ ] No horizontal overflow

Localization:
  [ ] Date format matches locale
  [ ] Single language throughout form
  [ ] Dropdown defaults are contextual
```
