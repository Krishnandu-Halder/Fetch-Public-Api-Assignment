# 📦 Fetch Users with Fetch API

This project demonstrates how to use the **JavaScript Fetch API** to retrieve user data from a public API (`https://jsonplaceholder.typicode.com/users`) and display it dynamically on a webpage. It includes **error handling**, **DOM manipulation**, and a **reload button** to refetch the data.

---

## 🚀 Features

* Fetches user data from [JSONPlaceholder Users API](https://jsonplaceholder.typicode.com/users).
* Displays:

  * User Name
  * Email Address
  * Street & City (from address object)
* Shows a loading message while fetching.
* Handles errors gracefully (e.g., no internet, API down).
* Includes a **Reload Data** button to re-fetch user information.
* Styled user cards with simple CSS.

---

## 🛠️ Technologies Used

* **HTML** → Page structure
* **CSS** → Styling user cards
* **JavaScript (ES6)** → Fetch API, Async/Await, Error Handling

---

## 📂 Project Structure

```
fetch-users/
 ├── index.html     # Main HTML file
 ├── style.css      # Styling for user cards
 └── script.js      # JavaScript logic (fetch + display users)
```

---

## 📜 Code Overview

### Fetching Data

```javascript
const response = await fetch("https://jsonplaceholder.typicode.com/users");
const users = await response.json();
displayUsers(users);
```

### Displaying Users

```javascript
function displayUsers(users) {
  users.forEach(user => {
    const card = document.createElement("div");
    card.classList.add("user-card");

    card.innerHTML = `
      <h3>${user.name}</h3>
      <p><b>Email:</b> ${user.email}</p>
      <p><b>Address:</b> ${user.address.street}, ${user.address.city}</p>
    `;

    userContainer.appendChild(card);
  });
}
```

---

## ▶️ How to Run

1. Clone this repo or copy files into a new folder.
2. Open `index.html` in **Chrome Browser** (or use VS Code Live Server).
3. User cards will load automatically.
4. Click **Reload Data** to fetch again.

---

## 🔑 Key Concepts Learned

* **Fetch API** for making network requests.
* **Promises & Async/Await** for asynchronous code.
* **JSON Parsing** with `.json()`.
* **Error Handling** using `try/catch` and `response.ok`.
* **DOM Manipulation** for creating and appending HTML elements dynamically.

---

## ❓ Interview Questions

1. What is the Fetch API?
2. How do promises work?
3. Difference between synchronous and asynchronous code?
4. How do you handle errors in Fetch?
5. What is JSON?
6. Explain async/await.
7. What are HTTP status codes?
8. What is a REST API?

---

## 📸 Demo Screenshot 


![image](./ss.png)
---

## 📌 License

This project is for **learning purposes** using the free [JSONPlaceholder API](https://jsonplaceholder.typicode.com/).
