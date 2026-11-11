# TIER 2 — FIELD EXERCISE: ALGORITHM THINKING

## 1. Problem Definition

The problem is to design an algorithm that allows a customer to withdraw money from an Automated Teller Machine (ATM) safely and correctly.

The ATM must:

- Identify and validate the customer's card.
- Verify the customer's PIN.
- Accept and validate the requested withdrawal amount.
- Confirm that the customer has sufficient funds.
- Confirm that the ATM has sufficient cash.
- Authorise and process the withdrawal.
- Dispense the correct amount of cash.
- Handle receipts and return the customer's card.
- Protect the customer's information.
- Record the transaction outcome and reset the machine.

The ATM must also handle errors without dispensing money incorrectly or charging the customer for cash they did not receive.

## 2. Understanding the Difference Between a Problem, an Algorithm and a Program

**Problem:** A customer wants to withdraw money from an ATM.

**Algorithm:** A clearly defined sequence of steps that explains how the ATM should perform the withdrawal, including what to do when something goes wrong.

**Program:** The actual implementation of the algorithm using a programming language that the computer can execute.

An algorithm describes the logic before it is translated into code.

## 3. ATM Withdrawal Algorithm

### Stage 1: Card Insertion and Validation

1. Start the ATM session.
2. Display: "Welcome. Please insert your card."
3. Wait for the customer to insert an ATM card.
4. Read the card information.
5. Check whether the card can be read.
6. If the card cannot be read:
   - Display "Unable to read card."
   - Eject the card if possible.
   - End the session.
7. Check whether the card is valid and has not expired.
8. If the card is invalid or expired:
   - Display an appropriate error message.
   - Eject the card.
   - End the session.
9. If the card is valid, proceed to PIN verification.

### Stage 2: PIN Verification

1. Set `failed_attempts = 0`.
2. Ask the customer to enter their four-digit PIN.
3. Hide the PIN characters while the customer enters them.
4. Send the verification request securely to the bank.
5. Wait for the bank's response.

If the bank cannot be reached:
- Display "Unable to verify your PIN. Please try again later."
- End the session safely.

If the bank confirms that the PIN is correct:
- Accept the PIN.
- Proceed to the next stage.

If the bank rejects the PIN:
- Increase `failed_attempts` by 1.
- Clear the entered PIN.
- If `failed_attempts` is less than 3, display "Incorrect PIN. Please try again."
- Allow the customer to enter the PIN again.

If the customer enters an incorrect PIN three consecutive times:
- Retain the card according to the assumed security policy.
- Display "Too many incorrect attempts. Please contact your bank."
- End the session.

### Stage 3: Withdrawal Amount and Validation

1. Ask the customer how much they want to withdraw.
2. Receive the requested amount.
3. Check whether the amount is a valid number.
4. Check whether the amount is greater than zero.
5. Check whether the amount follows the ATM's supported cash denominations.

For example, if the ATM only dispenses ₦500 and ₦1,000 notes, ₦20,500 is a valid amount, but ₦20,250 is not.

If the amount is invalid:
- Display "Invalid amount. Please enter a valid amount."
- Ask the customer to enter another amount.

If the amount is valid:
- Proceed to the balance check.

### Stage 4: Customer Account Balance Check

1. Request the customer's available balance from the bank.
2. Compare the requested amount with the available balance.

For example:

- Requested amount: ₦20,000.
- Available balance: ₦15,000.

If the requested amount is greater than the available balance:
- Do not dispense cash.
- Display "Insufficient funds."
- Allow the customer to enter a smaller amount or cancel the transaction.

The ATM must not assume that the customer can withdraw more money than is available in their account.

If sufficient funds are available, proceed to the ATM cash check.

### Stage 5: ATM Cash Availability Check

1. Check the amount of cash available inside the ATM.
2. Compare the requested amount with the available cash.

For example:

- Requested amount: ₦20,000.
- Cash available inside the ATM: ₦10,000.

If the ATM does not have enough cash:
- Do not proceed with the withdrawal.
- Display "This ATM is unable to dispense this amount at this time."
- Allow the customer to enter a smaller amount or cancel the transaction.

If sufficient cash is available, proceed to withdrawal authorisation.

### Stage 6: Withdrawal Authorisation and Cash Dispensing

1. Request withdrawal authorisation from the bank.
2. The bank must confirm or reserve the requested amount so that the transaction can be processed consistently.
3. If the bank declines the transaction:
   - Do not dispense cash.
   - Display the appropriate error message.
4. If the bank authorises the transaction:
   - Instruct the ATM to count and dispense the requested cash.
5. Confirm whether the cash was successfully dispensed.

If cash dispensing fails:
- Initiate the appropriate transaction reversal or recovery process.
- Inform the customer that the withdrawal could not be completed.
- Record the failure for reconciliation.

If cash dispensing succeeds:
- Proceed to cash collection.

The ATM must coordinate the bank's authorisation and physical cash dispensing. It must not leave the customer charged for cash that was not successfully dispensed.

### Stage 7: Cash Collection

1. Display "Please take your cash."
2. Start a waiting timer. For this exercise, assume 30 seconds.
3. Monitor the cash slot to determine whether the customer collects the money.

If the customer collects the cash within the allowed time:
- Confirm that the cash has been removed.
- Proceed to receipt handling.

If the customer does not collect the cash:
- Attempt to retract the cash into the ATM.
- Confirm whether the cash was successfully retracted.

If retraction is successful:
- Initiate the appropriate reversal of the withdrawal.
- Display "Cash retracted for your safety. Please contact your bank."
- Record the cash as retracted.
- End the session.

If retraction fails or the cash cannot be accounted for:
- Flag the transaction for investigation and reconciliation.
- Do not falsely report that the withdrawal has been reversed.
- End the session safely.

### Stage 8: Receipt Handling

Before authorising the withdrawal, ask:

"Would you like a receipt? Yes / No."

If the customer selects YES:
- Print the receipt after the withdrawal is successfully completed.
- Include the transaction date, time, withdrawal amount and relevant account information.
- Mask sensitive card information, showing only the last four digits where appropriate.
- Never display or print the customer's PIN.

If the printer is out of paper or fails:
- Do not cancel the successful withdrawal.
- Display "Receipt unavailable. Transaction completed."
- Record the receipt failure.

If the customer selects NO:
- Skip printing.
- Continue to card return.

### Stage 9: Card Return

1. Eject the customer's card.
2. Display "Please take your card."
3. Start another waiting timer. For this exercise, assume 30 seconds.
4. Monitor whether the customer removes the card.

If the customer collects the card:
- Confirm that the card has been removed.
- Display an appropriate completion message.
- End the session.

If the customer does not collect the card:
- Retract the card into the ATM if supported.
- Record that the card was retained.
- Display "Card retained for your safety. Please contact your bank."
- End the session.

Retaining the card does not automatically mean the withdrawal failed. If the customer already collected the cash, the withdrawal remains completed.

### Stage 10: Session Termination and Reset

Regardless of how the session ends, the ATM must:

1. Clear private customer information from the screen.
2. Remove sensitive transaction data from the active session.
3. Return to its welcome screen.
4. Record the transaction outcome and relevant events.

The system should distinguish between outcomes such as:

- Withdrawal completed.
- Withdrawal declined.
- Cash successfully retracted and reversal initiated or completed.
- Cash retraction failure requiring investigation.
- Card returned.
- Card retained.
- Receipt printed.
- Receipt unavailable.

This allows the bank to investigate and reconcile transactions accurately.

## 4. Simplified Algorithm Flow

```text
START
  |
  v
Insert Card
  |
  v
Read and Validate Card
  |
  +---- Invalid? ---- YES ----> Eject Card / End
  |
  NO
  |
  v
Request PIN
  |
  v
Verify PIN with Bank
  |
  +---- Incorrect? ---- YES ----> Increase Failed Attempts
  |                                  |
  |                                  v
  |                             Attempts < 3?
  |                               /       \
  |                             YES        NO
  |                              |          |
  |                         Request PIN   Retain Card / End
  |
  NO
  |
  v
Enter Withdrawal Amount
  |
  v
Validate Amount
  |
  +---- Invalid? ---- YES ----> Request New Amount
  |
  NO
  |
  v
Check Available Balance
  |
  +---- Insufficient? ---- YES ----> Retry or Cancel
  |
  NO
  |
  v
Check ATM Cash
  |
  +---- Insufficient? ---- YES ----> Retry or Cancel
  |
  NO
  |
  v
Request Bank Authorisation
  |
  +---- Declined? ---- YES ----> Display Error / End
  |
  NO
  |
  v
Dispense Cash
  |
  v
Confirm Dispensing
  |
  +---- Failed? ---- YES ----> Recovery / Reversal
  |
  NO
  |
  v
Wait for Customer to Collect Cash
  |
  +---- Not Collected? ---- YES ----> Retract Cash
  |                                      |
  |                                      v
  |                               Reverse or Reconcile
  |                                      |
  |                                      v
  |                                     End
  |
  NO
  |
  v
Handle Receipt
  |
  v
Return Card
  |
  +---- Card Not Collected? ---- YES ----> Retain Card
  |
  v
Clear Session Data
  |
  v
Record Transaction Outcome
  |
  v
Reset ATM
  |
  v
END
```

## 5. Programming Concepts Demonstrated

The ATM algorithm introduces several important programming concepts.

| Algorithm instruction | Programming concept | Explanation |
|---|---|---|
| `failed_attempts = 0` | Variable | Stores the number of failed PIN attempts. |
| `failed_attempts = failed_attempts + 1` | Assignment / counter | Updates the failed attempt count. |
| `IF card is valid` | Conditional statement | Makes a decision based on a condition. |
| `IF balance < requested_amount` | Comparison | Compares two numerical values. |
| `IF failed_attempts < 3` | Conditional statement | Determines whether another PIN attempt is allowed. |
| Request PIN again | Loop | Repeats an operation until a condition changes. |
| Wait for cash collection | Event / waiting condition | Allows the system to respond to customer actions. |
| End the session | Termination | Stops the current transaction process. |

## 6. Why Does the Algorithm Need to Be This Detailed?

A human ATM user may understand what withdrawing money means, but the ATM cannot rely on human assumptions.

It needs explicit instructions for every important decision.

For example:

- It cannot assume that every inserted card is valid.
- It cannot assume that every PIN is correct.
- It cannot assume that the customer has enough money.
- It cannot assume that the ATM has enough cash.
- It cannot assume that the customer will collect the cash.
- It cannot assume that the customer will remember to take the card.
- It cannot assume that the receipt printer will work.

Each situation requires a defined response.

An algorithm must therefore describe not only what happens when everything works correctly, but also what happens when something fails.

## 7. Conclusion

This exercise demonstrates that an algorithm is a structured sequence of instructions used to solve a problem.

The ATM withdrawal process is not simply:

Insert Card → Enter PIN → Enter Amount → Collect Cash.

It involves validation, comparisons, conditions, repetition, security checks, transaction processing and error handling.

By breaking the problem into smaller steps and defining what should happen at each stage, we make it possible to translate the algorithm into a working computer program.

**Objective achieved:** I have demonstrated how to think through a real-world problem, organise its solution into an ordered algorithm, and account for both successful and unsuccessful outcomes.