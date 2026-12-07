# form.fscss

> Pure CSS form system for the FSCSS ecosystem.
> Floating labels, validation states, and custom checkbox/radio/switch controls.

**MIT Licensed** · [github.com/fscss-ttr/form.fscss](https://github.com/fscss-ttr/form.fscss)
Requires FSCSS **v1.1.24+**

---

## Table of Contents

1. [What is form.fscss?](#1-what-is-formfscss)
2. [How It Works](#2-how-it-works)
3. [Installation](#3-installation)
4. [Design Tokens — `@form-root`](#4-design-tokens--form-root)
5. [Text Input + Floating Label](#5-text-input--floating-label)
6. [Textarea](#6-textarea)
7. [Select](#7-select)
8. [Validation States](#8-validation-states)
9. [Checkbox](#9-checkbox)
10. [Radio](#10-radio)
11. [Switch](#11-switch)
12. [Buttons](#12-buttons)
13. [Full Example — Signup Form](#13-full-example--signup-form)
14. [Design Token Reference](#14-design-token-reference)
15. [Tips & Gotchas](#15-tips--gotchas)

---

## 1. What is form.fscss?

**form.fscss** is a pure CSS form module built on [FSCSS](https://fscss.devtem.org). It covers the components every signup, checkout, or settings page needs — text inputs with floating labels, textareas, selects, checkboxes, radios, toggle switches, buttons, and inline validation states — using only native CSS mechanisms: the `:placeholder-shown`/adjacent-sibling floating-label trick, the checkbox-hack for custom controls, and CSS custom properties for theming.

**Components at a glance:**

| Mixin                 | What it builds                                             |
| ---------------------- | ------------------------------------------------------------ |
| `@form-root`           | Design token variables                                       |
| `@form-group`          | Field wrapper (required for floating labels)                 |
| `@form-input`          | Base text input styling                                      |
| `@form-label`          | Floating label element                                       |
| `@form-float`          | Connects group + input + label into the floating behavior    |
| `@form-textarea`       | Textarea, same visual language as input                      |
| `@form-select`         | Custom-styled `<select>`, native `appearance` stripped        |
| `@form-select-arrow`   | Custom dropdown arrow, no images                              |
| `@form-help`           | Helper/error text under a field                               |
| `@form-validation`     | `.is-error` / `.is-success` state styling                     |
| `@form-checkbox`       | Custom checkbox, checkmark via border-rotate, no SVG          |
| `@form-radio`          | Custom radio, dot via pseudo-element                          |
| `@form-switch`         | Toggle switch, track + sliding thumb                          |
| `@form-btn`            | Base button                                                    |
| `@form-btn-primary`    | Gradient-filled primary button                                 |
| `@form-btn-ghost`      | Outlined/transparent secondary button                          |

---

## 2. How It Works

Two native CSS mechanisms do all the heavy lifting — no JavaScript anywhere in this module:

**Floating labels** use the `:placeholder-shown` pseudo-class. Every floating input carries `placeholder=" "` (a literal space, not empty) so the browser can detect "is this field empty and unfocused" purely in CSS. `@form-float` reads that state via the adjacent-sibling combinator (`input + label`) and repositions the label when the input is focused or has a value.

**Checkbox/radio/switch controls** use the classic checkbox-hack: the real `<input>` is visually hidden (`opacity: 0`, zero size) but stays in the DOM and keeps native keyboard/click behavior. A sibling `<span>` is styled as the visible control, and `:checked + span` rules react to the hidden input's state. Fully accessible, fully native, zero JS.

---

## 3. Installation

**CDN / Runtime (prototyping):**

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.6/runtime.min.js" defer></script>
<style>
  @import((*) from form)
</style>
```

**CLI / Compiled:**

```bash
npm install -g fscss
fscss signup.fscss signup.css
```

---

## 4. Design Tokens — `@form-root`

Call once, writes to `:root` by default.

```css
@form-root()
```

```
--form-bg              #161422
--form-surface         #1c1a2e
--form-border          rgba(157,126,255,.2)
--form-border-focus    #9d7eff
--form-text            #e8e3ff
--form-muted           #6b6488
--form-placeholder     #4a456b

--form-accent          #9d7eff
--form-accent-2        #c4a8ff
--form-error           #ff5e7d
--form-success         #4fffb0

--form-radius          10px
--form-pad-x           16px
--form-pad-y           14px
--form-gap             20px
--form-speed           .18s
```

Override globally or scope to one form:

```css
.checkout-form {
  --form-accent: #ff6b35;
  --form-radius: 4px;
}
```

---

## 5. Text Input + Floating Label

```css
@form-group(.form-group)
@form-input(.form-input)
@form-label(.form-label)
@form-float(.form-group, .form-input, .form-label)
```

```html
<div class="form-group">
  <input class="form-input" type="text" placeholder=" ">
  <label class="form-label">Full name</label>
</div>
```

**The input must come before the label in markup**, and `placeholder=" "` (literal space) is required — both are what make `@form-float`'s CSS selectors work.

---

## 6. Textarea

```css
@form-textarea(.form-textarea)
```

```html
<div class="form-group">
  <textarea class="form-textarea" placeholder="Message"></textarea>
</div>
```

---

## 7. Select

```css
@form-select(.form-select)
@form-select-arrow(.form-select-wrap)
```

```html
<div class="form-select-wrap">
  <select class="form-select">
    <option>Creator</option>
    <option>Buyer</option>
  </select>
</div>
```

---

## 8. Validation States

```css
@form-help(.form-help)
@form-validation(.form-group)
```

Add `.is-error` or `.is-success` directly to `.form-group` in markup — the mixin only needs to be called once to register the rule:

```html
<div class="form-group is-error">
  <input class="form-input" type="email" placeholder=" ">
  <label class="form-label">Email address</label>
  <span class="form-help">Please enter a valid email</span>
</div>
```

---

## 9. Checkbox

```css
@form-checkbox(.form-checkbox)
```

```html
<label class="form-checkbox">
  <input type="checkbox" checked><span></span> I agree to the Terms
</label>
```

`<input>` then `<span>` must be adjacent siblings, no wrapping element between them.

---

## 10. Radio

```css
@form-radio(.form-radio)
```

```html
<label class="form-radio">
  <input type="radio" name="plan"><span></span> Monthly
</label>
<label class="form-radio">
  <input type="radio" name="plan"><span></span> Yearly
</label>
```

---

## 11. Switch

```css
@form-switch(.form-switch)
```

```html
<label class="form-switch">
  <input type="checkbox" checked><span></span>
</label>
```

---

## 12. Buttons

```css
@form-btn(.form-btn)
@form-btn-primary(.form-btn-primary)
@form-btn-ghost(.form-btn-ghost)
```

```html
<button class="form-btn form-btn-primary">Create account</button>
<button class="form-btn form-btn-ghost">Cancel</button>
```

---

## 13. Full Example — Signup Form

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.6/runtime.min.js" defer></script>

<style>
@import((*) from form)

@form-root()

body {
  min-height: 100vh;
  margin: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--form-bg);
  font-family: 'Syne', sans-serif;
}

.card {
  width: 100%;
  max-width: 380px;
  background: #1c1a2e;
  border: 1px solid var(--form-border);
  border-radius: 20px;
  padding: 32px;
}

@form-group(.form-group)
@form-input(.form-input)
@form-label(.form-label)
@form-float(.form-group, .form-input, .form-label)
@form-help(.form-help)
@form-validation(.form-group)
@form-select(.form-select)
@form-select-arrow(.form-select-wrap)
@form-checkbox(.form-checkbox)
@form-switch(.form-switch)
@form-btn(.form-btn)
@form-btn-primary(.form-btn-primary)
</style>

<div class="card">
  <div class="form-group">
    <input class="form-input" type="text" placeholder=" ">
    <label class="form-label">Full name</label>
  </div>

  <div class="form-group is-success">
    <input class="form-input" type="text" placeholder=" " value="devtemple_creator">
    <label class="form-label">Username</label>
    <span class="form-help">Username is available</span>
  </div>

  <div class="form-select-wrap">
    <select class="form-select">
      <option>Creator</option>
      <option>Buyer</option>
    </select>
  </div>

  <label class="form-checkbox">
    <input type="checkbox" checked><span></span> I agree to the Terms
  </label>

  <button class="form-btn form-btn-primary" style="width:100%;">Create account</button>
</div>
```

---

## 14. Design Token Reference

| Variable                | Default                    | Purpose                        |
| ------------------------ | ---------------------------- | -------------------------------- |
| `--form-bg`               | `#161422`                     | Page/section background          |
| `--form-surface`          | `#1c1a2e`                     | Field background                 |
| `--form-border`           | `rgba(157,126,255,.2)`        | Default field border             |
| `--form-border-focus`     | `#9d7eff`                     | Border color on focus            |
| `--form-text`             | `#e8e3ff`                     | Field text color                 |
| `--form-muted`            | `#6b6488`                     | Labels, helper text              |
| `--form-accent`           | `#9d7eff`                     | Primary accent (checked states)  |
| `--form-accent-2`         | `#c4a8ff`                     | Secondary gradient stop          |
| `--form-error`            | `#ff5e7d`                     | Error state color                |
| `--form-success`          | `#4fffb0`                     | Success state color              |
| `--form-radius`           | `10px`                        | Field corner radius              |
| `--form-pad-x` / `-pad-y` | `16px` / `14px`               | Field padding                    |
| `--form-gap`              | `20px`                        | Space between fields             |
| `--form-speed`            | `.18s`                        | Transition duration              |

---

## 15. Tips & Gotchas

**Floating labels need exact markup order:**

```html
<!-- ✅ input before label -->
<input class="form-input" placeholder=" ">
<label class="form-label">Email</label>

<!-- ❌ won't float — wrong order -->
<label class="form-label">Email</label>
<input class="form-input" placeholder=" ">
```

**`placeholder=" "` is required, not optional** — an empty `placeholder=""` doesn't reliably trigger `:placeholder-shown` in all browsers; a single space does.

**Checkbox/radio/switch all need adjacent siblings:**

```html
<!-- ✅ -->
<input type="checkbox"><span></span>

<!-- ❌ wrapping div breaks the + selector -->
<input type="checkbox"><div><span></span></div>
```

**Validation classes go on `.form-group`, not the input:**

```html
<div class="form-group is-error">
  <input class="form-input" ...>
</div>
```

**Prefix normalization** — vendor-prefixed properties (like `appearance` on `form-select`) use FSCSS's `-*-` shorthand instead of writing out `-webkit-`/`-moz-` manually.

---

MIT License · Built with [FSCSS](https://fscss.devtem.org) · [fscss-ttr](https://github.com/fscss-ttr)
