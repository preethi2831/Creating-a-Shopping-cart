## AIM: Create a Shopping Cart App

Create a Shopping Cart app where users can:
Add items to cart
Remove items
View total cost
Apply discounts

Use:

useReducer → to manage cart items and their quantities (ADD_ITEM, REMOVE_ITEM, CLEAR_CART)
useMemo → to compute total cart price and discounts efficiently (only when items change)
useCallback → to memoize addToCart and removeFromCart functions passed to child components (like <Product />)
useRef → to keep track of how many times the “Checkout” button was clicked (without triggering re-renders)

Hints:

useReducer stores all cart logic centrally
useMemo returns totalPrice
useRef holds checkoutCount
useCallback stabilizes cart operation functions


## Program :

CartReducer.js
```
// src/CartReducer.js

export const initialCart = [];

export function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM":
      const existingItem = state.find(item => item.id === action.payload.id);
      if (existingItem) {
        return state.map(item =>
          item.id === action.payload.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      } else {
        return [...state, { ...action.payload, quantity: 1 }];
      }
    case "REMOVE_ITEM":
      return state
        .map(item =>
          item.id === action.payload ? { ...item, quantity: item.quantity - 1 } : item
        )
        .filter(item => item.quantity > 0);
    case "CLEAR_CART":
      return [];
    default:
      return state;
  }
}
```

Product.js
```
// src/Product.js
import React from "react";

function Product({ product, addToCart, removeFromCart }) {
  return (
    <div style={{ border: "1px solid gray", padding: "10px", margin: "10px" }}>
      <h4>{product.name}</h4>
      <p>Price: ${product.price}</p>
      <button onClick={() => addToCart(product)}>Add</button>
      <button onClick={() => removeFromCart(product.id)}>Remove</button>
    </div>
  );
}

export default Product;
```
App.js
```
// src/App.js
import React, { useReducer, useMemo, useCallback, useRef } from "react";
import { cartReducer, initialCart } from "./CartReducer";
import Product from "./Product";

function ShoppingCartApp() {
  const [cart, dispatch] = useReducer(cartReducer, initialCart);
  const checkoutCount = useRef(0);

  // --- Memoized total price and discount ---
  const totalPrice = useMemo(() => {
    const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
    const discount = total > 100 ? total * 0.1 : 0; // 10% discount if total > $100
    return { total, discount, finalTotal: total - discount };
  }, [cart]);

  // --- Memoized functions for cart operations ---
  const addToCart = useCallback(item => dispatch({ type: "ADD_ITEM", payload: item }), []);
  const removeFromCart = useCallback(id => dispatch({ type: "REMOVE_ITEM", payload: id }), []);

  const handleCheckout = () => {
    checkoutCount.current += 1;
    alert(
      `Checked out ${checkoutCount.current} times.\nTotal: $${totalPrice.finalTotal.toFixed(2)}`
    );
    dispatch({ type: "CLEAR_CART" });
  };

  // --- Sample products ---
  const products = [
    { id: 1, name: "Laptop", price: 800 },
    { id: 2, name: "Phone", price: 500 },
    { id: 3, name: "Headphones", price: 150 },
  ];

  return (
    <div style={{ padding: "20px" }}>
      <h2>Shopping Cart</h2>

      <div>
        <h3>Products</h3>
        <div style={{ display: "flex" }}>
          {products.map(product => (
            <Product
              key={product.id}
              product={product}
              addToCart={addToCart}
              removeFromCart={removeFromCart}
            />
          ))}
        </div>
      </div>

      <div>
        <h3>Cart</h3>
        {cart.length === 0 ? (
          <p>Cart is empty</p>
        ) : (
          <ul>
            {cart.map(item => (
              <li key={item.id}>
                {item.name} x {item.quantity} = ${item.price * item.quantity}
              </li>
            ))}
          </ul>
        )}
        <p>Total: ${totalPrice.total.toFixed(2)}</p>
        <p>Discount: ${totalPrice.discount.toFixed(2)}</p>
        <p>
          <strong>Final Total: ${totalPrice.finalTotal.toFixed(2)}</strong>
        </p>
        <button onClick={handleCheckout} disabled={cart.length === 0}>
          Checkout
        </button>
      </div>
    </div>
  );
}

export default ShoppingCartApp;
```

## OUTPUT

<img width="816" height="757" alt="image" src="https://github.com/user-attachments/assets/bfe05149-bfbb-4ca4-b340-dc40655d9299" />

<img width="966" height="821" alt="image" src="https://github.com/user-attachments/assets/1f1290fe-4a91-43f3-a717-d5507fe3f297" />

## Result

Created Shopping Cart App Successfully .
