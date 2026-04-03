# Homework: Variables and Types. Basics of Functions

## Task 1: Droid Order

Declare a function `makeTransaction(quantity, pricePerDroid)` that:

- Takes:
  - `quantity` — number of droids
  - `pricePerDroid` — price per droid

- Returns:

```
"You ordered <quantity> droids worth <totalPrice> credits!"
```

### Example:

```javascript
console.log(makeTransaction(5, 3000)); // "You ordered 5 droids worth 15000 credits!"
console.log(makeTransaction(3, 1000)); // "You ordered 3 droids worth 3000 credits!"
console.log(makeTransaction(10, 500)); // "You ordered 10 droids worth 5000 credits!"
```

---

## Task 2: Product Delivery

Declare a function `getShippingMessage(country, price, deliveryFee)` that:

- Takes:
  - `country` — delivery country
  - `price` — product price
  - `deliveryFee` — delivery cost

- Returns:

```
"Shipping to <country> will cost <totalPrice> credits"
```

### Example:

```javascript
console.log(getShippingMessage("Australia", 120, 50)); // "Shipping to Australia will cost 170 credits"
console.log(getShippingMessage("Germany", 80, 20)); // "Shipping to Germany will cost 100 credits"
console.log(getShippingMessage("Sweden", 100, 20)); // "Shipping to Sweden will cost 120 credits"
```

---

## Task 3: Element Width

Declare a function `getElementWidth(content, padding, border)` that:

- Takes:
  - `content` — content width (e.g. "50px")
  - `padding` — horizontal padding per side
  - `border` — border width per side

- Returns:

A number representing total element width using `border-box`:

```
totalWidth = content + padding * 2 + border * 2
```

### Example:

```javascript
console.log(getElementWidth("50px", "8px", "4px")); // 74
console.log(getElementWidth("60px", "12px", "8.5px")); // 101
console.log(getElementWidth("200px", "0px", "0px")); // 200
```

---

## Notes

- Convert string values like `"50px"` to numbers using `parseFloat()`
- Ensure functions return correct values for any valid input
- Keep the test `console.log` calls for mentor review
