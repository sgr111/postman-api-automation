# Postman API Automation using Newman

## 📌 Project Overview

This project demonstrates automated API testing using Postman and Newman CLI.

## 🛠️ Tools Used

* Postman (API Testing)
* Newman (CLI Automation)
* Node.js
* FakeStore API

## Test Coverage

* GET all products
* GET single product
* POST create product
* PUT update product

## ▶️ How to Run Tests via Newman

```bash
newman run fakestore_collection.json -e fakestore-env.json
```

## 📊 Features

* Automated test assertions (pm.test)
* Environment variable support
* CLI execution using Newman
* Zero failed assertions

## 👨‍💻 Author

Sourabh Sagar