# E-Commerce Checkout System

A Java model of an online shop's checkout. It handles products that can expire, products that need shipping, stock limits and customer balances, then prints a shipment notice and a receipt.

**Stack:** Java 21 · Maven

## Features

- Products with or without an expiry date
- Shippable products with a weight
- Shopping cart that adds up quantities of the same product
- Checks before payment: empty cart, expired products, stock and customer balance
- Shipping notice with item weights and the total package weight
- Receipt with subtotal, shipping fee and remaining balance

## Design

| Class | Responsibility |
|---|---|
| `Product` | Name, price, stock and optional expiry date |
| `ShippedProducts` | A product with a weight that can be shipped |
| `Shipable` | Interface for anything that can be shipped |
| `Cart` | Products and quantities chosen by the customer |
| `Customer` | Customer name and balance |
| `CheckOutService` | Validates the order, takes the payment and prints the receipt |
| `ShippingService` | Collects shippable items and calculates their weight |

`ShippingService` depends only on the `Shipable` interface, so new kinds of shippable products can be added without changing it.

## Example

```java
Product cheese = new ShippedProducts("Cheese", 100, 10, LocalDate.now().plusDays(7), 200);
Product card = new Product("Scratch card", 50, 20);

Customer customer = new Customer("Sara", 1000);

Cart cart = new Cart();
cart.add(cheese, 2);
cart.add(card, 1);

CheckOutService.checkout(customer, cart);
```

Weights are in grams. Output:

```text
** Shipment notice **
2x Cheese 400g
Total package weight 0.4kg
** Checkout receipt **
2x Cheese 200
1x Scratch card 50
----------------------
Subtotal 250
Shipping 30
Amount 280
Customer current balance after payment: 720
----------------------
```

The order of the receipt lines may vary.

## Getting started

```bash
git clone https://github.com/Maramallah/FawryIntern.git
cd FawryIntern
mvn compile
```

To try the example, place it in the `main` method of `Main.java`, import `java.time.LocalDate` and run the class from your IDE.
