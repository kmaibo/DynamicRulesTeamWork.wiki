# API Documentation

---

##  Users

- GET /users/{id}
- POST /users
- PUT /users/{id}
- DELETE /users/{id}

---

##  Accounts

- GET /accounts/{id}
- POST /accounts
- PUT /accounts/{id}
- DELETE /accounts/{id}

---

##  Cards

- POST /cards?accountId={id}
- GET /cards/{number}
- DELETE /cards/{id}

---

##  Transactions

- GET /transactions/account/{accountId}
- DELETE /transactions/{id}

---

##  Deposit

- PATCH /deposit/{id}

---

##  Rules

- GET /rule
- POST /rule
- DELETE /rule/{productId}

---

##  Stats

- GET /rule/stats

---

##  Recommendations

- GET /recommendation/{userId}