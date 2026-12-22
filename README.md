# Electronic Purchasing System

**A Java console application that models the core workflows of an e-commerce system.**

Developed as part of an Object-Oriented Programming course, this team project focuses on domain modeling, object-oriented design and transaction workflows rather than a graphical interface or real payment integration.

## Features

- Manage buyer and seller accounts.
- Add standard and specially packaged products to seller inventories.
- Browse products by category and add items to a shopping cart.
- Simulate checkout and calculate order totals, including packaging fees.
- Maintain order history and recreate a cart from a past order.
- Validate user input and handle exceptional cases through a text-based menu.

## Technical highlights

| Concept | Implementation |
| --- | --- |
| Inheritance | `Buyer` and `Seller` extend `User`; `SpecialProduct` extends `Product` |
| Polymorphism | Specialized product pricing overrides the standard pricing behavior |
| Encapsulation | Domain classes manage their own fields and operations |
| Dynamic storage | Arrays grow when their capacity is reached |
| Exception handling | Custom exceptions and input validation |
| Comparable | Ordering of buyer and seller objects |

## Source overview

- [Main.java](Main.java) — interactive console menu.
- [Manager.java](Manager.java) — coordination of buyers, sellers, products and orders.
- [Buyer.java](Buyer.java), [Seller.java](Seller.java), [User.java](User.java) — account and inventory models.
- [Product.java](Product.java), [SpecialProduct.java](SpecialProduct.java) — product types and pricing.
- [Order.java](Order.java) — shopping cart and order data.

## Running locally

A Java Development Kit (JDK 8 or later) is required. From the cloned repository's root directory:

```bash
javac -d out *.java
java -cp out Mayshehory_Liadsalhi.Main
```

The program runs in the terminal. Start by creating a seller and a buyer, add a product to the seller, then add it to the buyer's cart.

This is an academic, in-memory simulation; it does not connect to a real payment provider or database.

## Contributors

May Shehory and Liad Salhi.
