Here are more examples for each concept:  

---

## **JSX (JavaScript XML)**
JSX allows embedding JavaScript expressions inside curly braces `{}`.  
### **Example 1: Embedding JavaScript Expressions**  
```jsx
const user = "Alice";
const element = <h1>Welcome, {user}!</h1>;
```
**Output:**  
👉 `Welcome, Alice!`

### **Example 2: Using JSX with Conditional Rendering**  
```jsx
const isLoggedIn = true;
const message = <h2>{isLoggedIn ? "Welcome Back!" : "Please Log In"}</h2>;
```
**Output:**  
👉 `Welcome Back!`

---

## **Components**  
React components are reusable UI blocks.

### **Example 1: Functional Component with Props**  
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

export default function App() {
  return <Welcome name="John" />;
}
```
**Output:**  
👉 `Hello, John!`

### **Example 2: Class Component with State**  
```jsx
import React, { Component } from "react";

class Counter extends Component {
  constructor() {
    super();
    this.state = { count: 0 };
  }

  increment = () => {
    this.setState({ count: this.state.count + 1 });
  };

  render() {
    return (
      <div>
        <h2>Count: {this.state.count}</h2>
        <button onClick={this.increment}>Increase</button>
      </div>
    );
  }
}

export default Counter;
```
**Output:**  
👉 Displays a counter that increments when clicked.

### **Example 3: Arrow Function Component**  
```jsx
const Message = ({ text }) => <p>{text}</p>;

export default function App() {
  return <Message text="React is fun!" />;
}
```
**Output:**  
👉 `React is fun!`

---

## **Props and State**  
Props are read-only, while the state can be modified.

### **Example 1: Passing Multiple Props**  
```jsx
function UserProfile({ name, age }) {
  return <h2>{name} is {age} years old.</h2>;
}

export default function App() {
  return <UserProfile name="Alice" age={25} />;
}
```
**Output:**  
👉 `Alice is 25 years old.`

### **Example 2: Using State to Toggle Content**  
```jsx
import { useState } from "react";

function ToggleText() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <button onClick={() => setIsVisible(!isVisible)}>Toggle</button>
      {isVisible && <p>This text appears and disappears.</p>}
    </div>
  );
}

export default ToggleText;
```
**Output:**  
👉 Clicking the button shows/hides the text.

---

## **Event Handling**  
Handling user interactions in React.

### **Example 1: Button Click Event**  
```jsx
function ClickHandler() {
  function showAlert() {
    alert("Button Clicked!");
  }

  return <button onClick={showAlert}>Click Me</button>;
}

export default ClickHandler;
```
**Output:**  
👉 Clicking the button shows an alert.

### **Example 2: Handling Input Change**  
```jsx
import { useState } from "react";

function InputHandler() {
  const [input, setInput] = useState("");

  return (
    <div>
      <input 
        type="text" 
        placeholder="Type something..." 
        onChange={(e) => setInput(e.target.value)}
      />
      <p>You typed: {input}</p>
    </div>
  );
}

export default InputHandler;
```
**Output:**  
👉 Displays typed text dynamically.

---

## **React Hooks**  
React hooks add state and lifecycle features to functional components.

### **Example 1: useState Hook - Counter**  
```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increase</button>
    </div>
  );
}

export default Counter;
```
**Output:**  
👉 Clicking increases the counter.

### **Example 2: useEffect Hook - Fetching Data**  
```jsx
import { useState, useEffect } from "react";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(response => response.json())
      .then(data => setUsers(data));
  }, []);

  return (
    <div>
      <h2>User List</h2>
      <ul>
        {users.map(user => <li key={user.id}>{user.name}</li>)}
      </ul>
    </div>
  );
}

export default UserList;
```
**Output:**  
👉 Fetches and displays a list of users.

---

Would you like more advanced examples? 🚀
