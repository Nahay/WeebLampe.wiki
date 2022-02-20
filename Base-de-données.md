# MEA

![MEA](https://raw.githubusercontent.com/Nahay/Assets/master/Weeb%20Lampe/MEA.png)

<br/>

# Script

```sql
CREATE TABLE Admin (
  id INTEGER NOT NULL PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  password VARCHAR(50) NOT NULL
)

CREATE TABLE Category (
  id INTEGER NOT NULL PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
)

CREATE TABLE _Order (
  id INTEGER NOT NULL PRIMARY KEY,
  orderDate DATETIME NOT NULL,
  clientName VARCHAR(50) NOT NULL,
  fullClientAdress VARCHAR(50) NOT NULL,
  clientPC VARCHAR(5) NOT NULL,
  clientCity VARCHAR(50) NOT NULL,
  clientEmail VARCHAR(50) NOT NULL,
)

CREATE TABLE Product (
  id INTEGER NOT NULL PRIMARY KEY,
  description VARCHAR(50) NOT NULL,
  price decimal(15,2) NOT NULL,
  image VARCHAR(200) NOT NULL,
  idCategory INTEGER references Category
)

CREATE TABLE Contain (
  idOrder INTEGER NOT NULL references _Order,
  idProduct INTEGER NOT NULL references Product,
  quantity INTEGER NOT NULL,
  PRIMARY KEY (idOrder, idProduct)
)
```