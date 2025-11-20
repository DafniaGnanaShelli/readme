-- Question 1: Create raw table and load CSV
CREATE TABLE SalesRaw (
    OrderID INT,
    CustomerID INT,
    Product VARCHAR(50),
    Category VARCHAR(50),
    Quantity INT,
    Price DECIMAL(10,2),
    OrderDate DATE,
    Region VARCHAR(50)
);

LOAD DATA INFILE '/path/to/sales_data.csv'
INTO TABLE SalesRaw
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

-- Create cleaned table
CREATE TABLE SalesCleaned (
    OrderID INT,
    CustomerID INT,
    Product VARCHAR(50),
    Category VARCHAR(50),
    Quantity INT,
    Price DECIMAL(10,2),
    OrderDate DATE,
    Region VARCHAR(50)
);

-- Step-by-step ETL
INSERT INTO SalesCleaned (OrderID, CustomerID, Product, Category, Quantity, Price, OrderDate, Region)
SELECT * FROM SalesRaw;

DELETE FROM SalesCleaned
WHERE CustomerID IS NULL OR Product IS NULL;

UPDATE SalesCleaned
SET Quantity = ABS(Quantity)
WHERE Quantity < 0;

UPDATE SalesCleaned
SET Price = ABS(Price)
WHERE Price < 0;

UPDATE SalesCleaned
SET OrderDate = STR_TO_DATE(OrderDate, '%Y-%m-%d')
WHERE OrderDate IS NOT NULL;

-- Analysis queries
SELECT Category, SUM(Quantity*Price) AS TotalSales
FROM SalesCleaned
GROUP BY Category
ORDER BY TotalSales DESC;

SELECT Region, SUM(Quantity*Price) AS TotalSales
FROM SalesCleaned
GROUP BY Region
ORDER BY TotalSales DESC;

-- Question 2: Data warehouse
CREATE TABLE CustomerDim (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(50),
    Region VARCHAR(50)
);

CREATE TABLE ProductDim (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(50),
    Category VARCHAR(50)
);

CREATE TABLE SalesFact (
    SaleID INT PRIMARY KEY,
    CustomerID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2),
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES CustomerDim(CustomerID),
    FOREIGN KEY (ProductID) REFERENCES ProductDim(ProductID)
);

INSERT INTO CustomerDim VALUES 
(1, 'Alice', 'North'), 
(2, 'Bob', 'South');

INSERT INTO ProductDim VALUES
(1, 'Laptop', 'Electronics'),
(2, 'Shirt', 'Clothing');

INSERT INTO SalesFact VALUES
(1, 1, 1, 2, 500, '2025-11-01'),
(2, 2, 2, 3, 30, '2025-11-02');

-- Queries on data warehouse
SELECT p.Category, SUM(s.Quantity*s.Price) AS TotalSales
FROM SalesFact s
JOIN ProductDim p ON s.ProductID = p.ProductID
GROUP BY p.Category;

SELECT c.Region, SUM(s.Quantity*s.Price) AS TotalSales
FROM SalesFact s
JOIN CustomerDim c ON s.CustomerID = c.CustomerID
GROUP BY c.Region;

-- Question 3: ETL (already covered in step-by-step above)
-- Extract, Transform, Load into SalesCleaned (see above)
-- Aggregation queries
SELECT Category, SUM(Quantity*Price) AS TotalSales
FROM SalesCleaned
GROUP BY Category;

SELECT Region, SUM(Quantity*Price) AS TotalSales
FROM SalesCleaned
GROUP BY Region;
