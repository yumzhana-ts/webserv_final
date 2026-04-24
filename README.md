# 🌐 Webserv — HTTP Server (C++98)

High-performance, non-blocking HTTP server implemented from scratch in **C++98**, using low-level system calls and event-driven I/O.

---

## 📌 Overview

This project focuses on building a production-like web server under strict constraints:

* no external libraries
* no blocking operations
* full control over networking, I/O, and request handling

The server is fully compatible with standard web browsers and supports real-world HTTP workflows.

---

## ⚙️ Core Features

* Non-blocking architecture using a **single `epoll()` 
* Concurrent client handling
* HTTP methods:
  * `GET`
  * `POST`
  * `PUT`
  * `DELETE`
* Static file serving
* File uploads
* CGI execution (bash, Python scripts)
* Multiple ports
* Configurable via custom configuration file
* Default and custom error pages

---

## 🧠 Architecture

The server is designed using **Object-Oriented Design Patterns** to ensure modularity and scalability:

* **Chain of Responsibility**
  Request pipeline built as a sequence of handlers, enabling flexible request processing and easy extensibility.

* **Strategy Pattern**
  Response generation is abstracted into interchangeable strategies.

* **Factory Pattern**
  Centralized error handling via an Error Factory ensures consistent HTTP responses.

* **Singleton Pattern**
  Used for global components:

  * server configuration
  * session management
  * file management

<img width="563" height="491" alt="image" src="https://github.com/user-attachments/assets/faae1dd4-07ec-4c4e-9fba-ff151cc90636" />    

---

## ⚡ I/O & System Design

* Fully **event-driven**, non-blocking server
* All socket operations go through `epoll()` (read/write monitored simultaneously)

---

## 🔧 CGI Support

Implemented using:

* `fork()`
* `execve()`
* `pipe()`
* `dup2()`

Provides dynamic content execution while maintaining non-blocking server behavior.


---

## 📊 Performance

Stress-tested with Siege:

* Stable under high load
* Successfully handled **100 concurrent requests**
* No hanging connections

---

## 🧪 Validation

* Behavior verified against **NGINX**
* Correct HTTP status codes and headers
* Tested with real browsers

---

## 🏆 Result

* Fully compliant with all requirements
* Bonus features implemented
* Final score: **125 / 125**

<img width="945" height="383" alt="image" src="https://github.com/user-attachments/assets/6b91b65b-ec55-468c-9115-975c0aa07590" />

  

---

## 💡 Highlights

* Built a complete HTTP server from scratch
* Strong understanding of:

  * non-blocking I/O
  * network programming
  * process management
  
* Applied design patterns in a real system
* Focused on robustness and scalability under constraints

