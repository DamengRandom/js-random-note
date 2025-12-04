# Try-Catch

## When to use try-catch?

1. `Recovering from an Error and Proceeding`: When a failure in a non-critical operation should not stop the entire process.

Example:

```js
function logToMultipleSystems(message) {
  try {
    logToElasticsearch(message);
  } catch (e) {
    console.warn("Elasticsearch log failed, continuing...");
  } // Don't re-throw

  try {
    logToS3(message);
  } catch (e) {
    console.warn("S3 log failed, continuing...");
  } // Don't re-throw
}
```

2. `Distinct, Independent Operations`: When two operations are logically separate and have completely different error handling requirements that can't be managed by the same parent block.

3. `Cleaning Up After a Error in the Main Logic`: This is the "try-finally" pattern, which is different but looks nested.

Example:

```js
try {
  // Acquire resource
  const resource = acquireExpensiveResource();
  try {
    // Use resource
    useResource(resource);
  } finally {
    // ALWAYS release the resource, even if an error was thrown above
    resource.release();
  }
} catch (error) {
  // Handle errors from acquisition or usage
}
```


## Try-catch in nested code logics, eg: multiple try catch, avoid? 

### Not good code example - Nested try-catch

1. Code:

```js
function processOrder(orderData) {
  try {
    validateOrder(orderData);
    try {
      const user = getUserFromDB(orderData.userId);
      try {
        const inventory = checkInventory(orderData.productId);
        try {
          const payment = processPayment(user, orderData.amount);
          try {
            updateInventory(orderData.productId, orderData.quantity);
            sendConfirmationEmail(user.email);
          } catch (inventoryUpdateError) {
            // How to handle this? We already took the payment!
            refundPayment(payment.id); // This might also throw!
            logError("Inventory update failed", inventoryUpdateError);
          }
        } catch (paymentError) {
          logError("Payment failed", paymentError);
        }
      } catch (inventoryError) {
        logError("Inventory check failed", inventoryError);
      }
    } catch (dbError) {
      logError("User lookup failed", dbError);
    }
  } catch (validationError) {
    logError("Validation failed", validationError);
  }
}
```

2. Whats wrong with above code?

- `The Pyramid of Doom`: The code becomes heavily indented and difficult to follow horizontally.

- `Error Handling Complexity`: The inventoryUpdateError block is a nightmare. It has to handle a failure after a payment was already taken, requiring a complex rollback (which can also fail!).

- `Swallowed Context`: It's hard to understand the full story when an error occurs. Did the payment fail because the user was invalid, or because the inventory was empty?

- `Violation of Single Responsibility Principle`: The function is doing too much: validation, DB access, payment processing, etc. This directly leads to the complex error handling.


### Better code example

1. Code:

```js
// -- Low-level, specific functions --
function validateOrder(orderData) {
  if (!orderData.userId) {
    throw new Error("Invalid order: Missing userId");
  }
  // ... more validation
}

function getUser(userId) {
  // Let this throw a specific error if user not found
  return db.getUser(userId);
}

function checkAndReserveInventory(productId, quantity) {
  const isAvailable = db.checkInventory(productId) >= quantity;
  if (!isAvailable) {
    throw new Error("Insufficient inventory");
  }
  // ... logic to reserve the item
}

// -- High-level orchestrator --
async function processOrder(orderData) {
  let paymentResult = null;

  try {
    // Step 1: Validate input (throws ValidationError)
    validateOrder(orderData);

    // Step 2: Fetch data & check resources (throws NotFoundError, InventoryError)
    const user = await getUser(orderData.userId);
    await checkAndReserveInventory(orderData.productId, orderData.quantity);

    // Step 3: Process payment (throws PaymentError)
    paymentResult = await processPayment(user, orderData.amount);

    // Step 4: Finalize the order
    await updateInventory(orderData.productId, orderData.quantity);
    await sendConfirmationEmail(user.email);

    return { success: true, paymentId: paymentResult.id };

  } catch (error) {
    // Centralized error handling and rollback logic
    await handleOrderFailure(error, paymentResult); // for some logging systems ~
    // Re-throw or return a standardized error object
    return { success: false, error: error.message };
  }
}

// -- Specialized rollback/cleanup function --
async function handleOrderFailure(error, paymentResult) {
  logError("Order processing failed", error);

  // If payment was taken but something else failed, try to refund
  if (paymentResult) {
    try {
      await refundPayment(paymentResult.id);
      logInfo("Payment successfully refunded after failure.");
    } catch (refundError) {
      // This is critical! Log it aggressively.
      logCritical("FAILED TO REFUND PAYMENT", refundError, paymentResult);
      // Might need to alert a human operator here.
    }
  }
}
```

2. Why above code better?

- `Flat and Readable`: The main `processOrder` function is now a linear, easy-to-follow sequence.

- `Clear Responsibility`: Each function does one thing and has a clear reason to throw an error.

- `Centralized Handling`: The `catch` block in `processOrder` is the single place where all failures are handled, making rollback logic more manageable.

- `Use a Single Top-Level Try-Catch with Error Propagation`: Let errors bubble up from helper functions to a central handler. This is often used with the "Extract Method" pattern.

Example:

```js
function mainApp() {
  try {
    processOrder(orderData);
  } catch (error) {
    console.error("A critical application error occurred:", error);
    // Gracefully shut down or notify the user
  }
}
// processOrder and its helper functions don't need their own try-catch
// unless they can handle the error at that specific level.
```
