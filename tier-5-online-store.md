# TIER 5 — ARCHITECTURE CHALLENGE: EXPLAIN THE WHOLE SYSTEM

## 1. Introduction

An online store is an example of how different computer components work together to solve a real-world problem.

When a customer purchases a product, the system must receive information, follow instructions, process the information, store relevant records and produce an appropriate result.

This exercise explains the journey of an online order through six stages:

1. Customer Input
2. Application/Program
3. Instructions
4. Processing
5. Stored Data
6. Output

## 2. Stage One: Customer Input

Customer input refers to the information a customer provides to an application when placing an order.

For example, imagine a customer wants to purchase two HP laptops.

The information provided includes:

| Information | Example |
|---|---|
| Customer name | Victor |
| Phone number | 0803-XXX-XXXX |
| Email address | victor@example.com |
| Product | HP Laptop |
| Quantity | 2 |
| Delivery address | No. 12, Fate Road, Ilorin, Kwara State |
| Payment method | Bank Transfer |
| Order confirmation | Customer clicks Place Order |

The store needs this information for different purposes:

- The customer's name identifies who is making the purchase.
- The phone number allows the store or delivery rider to contact the customer.
- The email address can be used to send order confirmations and receipts.
- The product and quantity identify what the customer wants to purchase.
- The delivery address tells the store where to send the product.
- The payment method indicates how the customer intends to pay.
- The order confirmation indicates that the customer wants to proceed.

For card payments, sensitive card information should be handled through a trusted payment provider. The store should not store the card security code (CVV).

**Why this stage matters:**

Without the required information, the application may not be able to identify the customer, determine the requested product, arrange delivery or process payment.

## 3. Stage Two: Application/Program

The application is the software through which the customer interacts with the online store.

It has two important parts: the frontend and the backend.

### A. Frontend — What the Customer Sees

The frontend is the part of the application that the customer sees and interacts with.

It includes:

- Product images and descriptions.
- Product prices.
- Add to Cart buttons.
- Quantity selection.
- Delivery information forms.
- Payment options.
- Place Order buttons.

Its responsibility is to display information and collect customer input.

### B. Backend — What Happens Behind the Scenes

The backend is the part of the application that processes the information received from the frontend.

It is responsible for tasks such as:

- Checking product availability.
- Validating customer information.
- Calculating the order total.
- Reserving available stock.
- Communicating with the payment provider.
- Saving order information in the database.
- Returning the appropriate response to the frontend.

### The Difference

The frontend collects and displays information, while the backend processes information and makes decisions according to the application's instructions.

An online store needs both parts to work together.

If the frontend fails, customers may not be able to interact with the store. If the backend fails, the application may be unable to process orders even when the website is still visible.

## 4. Stage Three: Instructions

Instructions are the rules and steps the program follows to process an order.

The system must not simply accept every request without checking it.

For example, before accepting an order for two HP laptops, the program must determine whether the requested quantity is available.

A reasonable sequence is:

1. Receive the customer's order.
2. Validate the customer's information.
3. Check whether the requested product exists.
4. Check whether the requested quantity is valid.
5. Check available stock.
6. Temporarily reserve the required stock.
7. Calculate the product cost and delivery fee.
8. Initiate and verify payment.
9. Confirm the order after successful payment.
10. Save the order and update the relevant records.
11. Send the result to the customer.

The sequence matters because skipping important checks can produce incorrect results.

### What Happens If Stock Is Not Checked?

Imagine a customer pays ₦905,000 for two laptops, but the store later discovers that there are no laptops available.

The store may have to refund the customer, apologise and deal with the loss of customer trust.

This is why stock availability must be checked before payment is completed.

Temporarily reserving stock also helps prevent two customers from purchasing the same remaining units simultaneously.

**Connection to Tier 2:**

This is similar to the ATM withdrawal algorithm. An ATM must check available cash before dispensing money. Likewise, an online store must check product availability before completing a purchase.

## 5. Stage Four: Processing

Processing is where the application performs calculations, validates information and makes decisions.

Consider the following order:

| Item | Value |
|---|---:|
| Product | HP Laptop |
| Unit price | ₦450,000 |
| Quantity | 2 |
| Delivery fee | ₦5,000 |

### A. Calculate the Product Total

The product total is calculated by multiplying the unit price by the quantity.

```text
₦450,000 × 2 = ₦900,000
```

### B. Add the Delivery Fee

The customer must also pay for delivery.

```text
₦900,000 + ₦5,000 = ₦905,000
```

Therefore:

**Total amount = (Unit Price × Quantity) + Delivery Fee**

**Total amount = ₦905,000**

### C. Validate the Quantity

The application must ensure that the customer enters a valid quantity.

For example:

- Quantity = 2: Valid.
- Quantity = 0: Invalid.
- Quantity = -2: Invalid.

If the quantity is zero, the customer is requesting no laptops.

If the quantity is negative, the customer is requesting an impossible number of products.

The program should therefore check:

```python
if quantity <= 0:
    print("Quantity must be 1 or more.")
```

The application should reject the invalid input instead of continuing with the calculation.

### D. Validate Stock Availability

The program must also compare the requested quantity with the available stock.

For example:

```text
Requested quantity = 2
Available stock = 5
```

The order can proceed because sufficient stock is available.

However:

```text
Requested quantity = 2
Available stock = 1
```

The order cannot proceed as requested.

### E. Verify Payment

After the necessary checks and stock reservation, the application communicates with the payment provider.

The order should only be treated as successfully paid when the payment provider confirms the transaction.

If payment fails or remains unconfirmed, the system must not treat the order as paid or release it for delivery.

**Connection to Tier 3:**

The calculator exercise demonstrated how input is received, processed and converted into output.

The online store follows the same principle:

- Input: Product price, quantity and delivery fee.
- Processing: Validation and calculations.
- Output: The total amount and order result.

## 6. Stage Five: Stored Data

After processing an order, the system needs to store relevant information in a database.

A database allows the store to retrieve, manage and update information later.

The following information should be recorded:

| Data Category | Information to Store |
|---|---|
| Order identification | Unique order ID |
| Customer details | Name, phone number and email |
| Delivery information | Full delivery address |
| Product details | Product name, product ID and quantity |
| Pricing information | Unit price, product total and delivery fee |
| Payment information | Payment method, payment reference and payment status |
| Order status | Processing, shipped, delivered or cancelled |
| Date and time | When the order was placed |
| Delivery information | Tracking number and delivery updates, when available |

For example:

```text
Order ID: ORD-2026-00123
Customer: Victor
Product: HP Laptop
Quantity: 2
Unit Price: ₦450,000
Product Total: ₦900,000
Delivery Fee: ₦5,000
Total: ₦905,000
Payment Method: Bank Transfer
Payment Status: Paid
Order Status: Processing
Delivery Address: Ilorin, Kwara State
```

The database should also record unsuccessful payment attempts where necessary, without incorrectly marking them as successful purchases.

Sensitive payment information, such as a card CVV, should not be stored.

### Why Is Stored Data Important?

Imagine Victor contacts the store two days after placing his order and asks:

"Where is my laptop?"

The store can search for his order using the unique order ID and retrieve the relevant information.

It can determine:

- Whether payment was successful.
- Which product he purchased.
- Where the product should be delivered.
- Whether the order is still processing.
- Whether the product has been shipped.

Without stored data, the application would have difficulty retrieving and managing the customer's order after the initial interaction.

## 7. Stage Six: Output

Output is the result the application produces after processing the customer's request.

The output depends on what happens during processing.

The system must provide a clear and appropriate response for each situation.

### A. Successful Order

If the product is available and payment is confirmed, the customer receives a success message.

Example:

```text
Thank you, Victor!

Your order was successful.

Order ID: ORD-2026-00123
Product: HP Laptop × 2
Total Paid: ₦905,000
Delivery to: Ilorin, Kwara State

Your order is being processed.
A confirmation email has been sent to you.
```

The system may also send an SMS or email receipt.

This assures the customer that the order has been received and payment confirmed.

### B. Product Out of Stock

If the requested product is unavailable, the application should inform the customer.

Example:

```text
Sorry!

HP Laptop is currently out of stock.

Please try another product or check back later.

Your order has not been completed.
```

The application should not proceed with payment for an unavailable product.

### C. Payment Failure

If payment is not confirmed, the application should communicate the problem.

Example:

```text
Payment was not confirmed.

Your order has not been completed.

Please check your payment details and try again,
or choose another payment method.

If your account was debited, please contact
your bank or payment provider for assistance.
```

The system should record the failed or pending payment status appropriately.

It must not mark the order as paid or release the product for delivery without payment confirmation.

## 8. The Complete Journey of an Online Order

The entire process can be summarised as follows:

```text
CUSTOMER INPUT
      |
      v
FRONTEND / WEBSITE
      |
      v
BACKEND APPLICATION
      |
      v
PROGRAM INSTRUCTIONS
      |
      v
VALIDATION AND PROCESSING
      |
      +------ Check product availability
      |
      +------ Validate quantity
      |
      +------ Calculate total price
      |
      +------ Reserve stock
      |
      +------ Verify payment
      |
      v
DATABASE
      |
      +------ Save customer information
      |
      +------ Save order details
      |
      +------ Record payment status
      |
      v
OUTPUT
      |
      +------ Successful order
      |
      +------ Product unavailable
      |
      +------ Payment not confirmed
```

### Explanation in One Sentence

Customer input goes to the website, which sends the information to the backend. The backend follows instructions to validate the order, check stock, calculate the total amount and verify payment. The system then stores the relevant information in a database and returns the appropriate result to the customer.

## 9. Conclusion

An online store demonstrates how different computer concepts work together to solve a real-world problem.

The customer provides input, the application receives it, the program follows instructions, processing takes place, relevant information is stored and an output is produced.

Each stage depends on the others.

Without input, the program has no customer request to process. Without instructions, the program has no defined steps to follow. Without processing, the system cannot validate or calculate the order. Without stored data, the store may not be able to retrieve the order later. Without output, the customer may not know whether the transaction succeeded.

This demonstrates that a computer system is not simply a collection of unrelated operations. It is a coordinated process in which information is represented, processed and transformed into useful results.
