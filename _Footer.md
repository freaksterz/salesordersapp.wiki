
CREATE TABLE `Product` (
  `Product_Code` CHAR(30) NOT NULL,
  `Description` VARCHAR(150),
  `Price` DECIMAL(10,2) NOT NULL,
  `Prod_Quantity` INT NOT NULL,
  PRIMARY KEY (`Product_Code`)
);

CREATE TABLE `Customer` (
  `Cust_Code` VARCHAR(30) NOT NULL,
  `Cust_Name` VARCHAR(40) NOT NULL,
  `Adress` VARCHAR(100),
  `Phone1` VARCHAR(15) NOT NULL,
  `Phone2` VARCHAR(15),
  `Credit_Limit` DECIMAL(10,2) NOT NULL,
  `Current_Limit` DECIMAL(10,2) NOT NULL,
  PRIMARY KEY  (`Cust_Code`)
);

CREATE TABLE `OrderLines` (
  `Product_Code` VARCHAR(30) NOT NULL,
  `OrderNumber` VARCHAR(30) NOT NULL,
  `Order_Quantity` INT NOT NULL,
  `Unit_Price` DECIMAL(10,2),
  `Total_Price` DECIMAL(10,2),
  Primary key (Product_Code,OrderNumber),
  FOREIGN KEY (`Product_Code`) REFERENCES Product(`Product_Code`),
  FOREIGN KEY (`OrderNumber`) REFERENCES SaleOrder(`OrderNumber`)

);

CREATE TABLE `SaleOrder` (
  `OrderNumber` VARCHAR(30) NOT NULL,
  `Cust_Code` VARCHAR(40),
  `Total_Price` DECIMAL(10,2),
  `Order_No` INT NOT NULL,
  PRIMARY KEY  (`OrderNumber`)
);



ALTER TABLE `OrderLines` ADD CONSTRAINT `OrderLines_fk1` FOREIGN KEY (`Product_Code`) REFERENCES Product(`Product_Code`);
ALTER TABLE `SaleOrder` ADD CONSTRAINT `SaleOrder_fk1` FOREIGN KEY (`Cust_Code`) REFERENCES Customer(`Cust_Code`);