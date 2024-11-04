# AGGREGATE FUNCTION
1) SELECT SUM(amount) AS total_amount FROM customer;

![Screenshot 2024-11-04 192015](https://github.com/user-attachments/assets/67d76e66-f036-439f-b3da-a2abb66bcff4)

2) Average Amount of Orders

   SELECT AVG(amount) AS average_amount FROM customer;
![Screenshot 2024-11-04 192211](https://github.com/user-attachments/assets/c776a0e1-918a-41d7-99dd-7e7d82513a05)

   
3)Maximum Order Amount
SELECT MAX(amount) AS max_amount FROM customer;
![Screenshot 2024-11-04 192420](https://github.com/user-attachments/assets/5b0e8b6e-f4cb-44ed-9c9a-c2d2bbcb9699)

4)Minimum Order Amount
SELECT MIN(amount) AS min_amount FROM customer;
![Screenshot 2024-11-04 192832](https://github.com/user-attachments/assets/ec057858-8572-4bdf-a2ac-a67937f6e52c)

5)Count of All Customers
SELECT COUNT(cus_id) AS total_customers FROM customer;
![Screenshot 2024-11-04 193039](https://github.com/user-attachments/assets/3100c3fd-dbe8-442a-a3e9-469ea5a090bf)
6)Total Amount Spent by Each Customer
SELECT cname, SUM(amount) AS total_spent FROM customer GROUP BY cname;
   
![Screenshot 2024-11-04 193156](https://github.com/user-attachments/assets/bf8fe4dc-2f72-426a-b563-9a7166e1c72c)
7) Average Amount of Orders Greater Than a Specific Value (e.g., 5000)*
SELECT cname, SUM(amount) AS total_spent FROM customer GROUP BY cname;
   
![Screenshot 2024-11-04 193351](https://github.com/user-attachments/assets/f86a50dd-bb2b-41a6-9375-691a8a5a5465)
8)Count of Orders with Amount Greater Than 10,000
 SELECT COUNT(*) AS orders_above_10000 FROM customer WHERE amount > 10000;
![Screenshot 2024-11-04 193742](https://github.com/user-attachments/assets/0b614905-1d47-46cf-916b-a8a3cd9a603b)

# STRING FUNCTION
1)Uppercase the Customer Name (cname)
SELECT cus_id, UPPER(cname) AS UppercaseName, orders, amount
   FROM customer;
![Screenshot 2024-11-04 194139](https://github.com/user-attachments/assets/ba0345ff-60b6-44cb-9d89-32c836158768)
2)Length of Customer Name (cname):
SELECT cus_id, cname, LENGTH(cname) AS NameLength, orders, amount
   FROM customer;
![Screenshot 2024-11-04 194524](https://github.com/user-attachments/assets/0241c8c2-526c-40b4-822e-f982f02f7aef)
3)Extract the First 3 Characters of orders

SELECT cus_id, cname, SUBSTRING(orders, 1, 3) AS OrderPrefix, amount
   FROM customer;
![Screenshot 2024-11-04 194738](https://github.com/user-attachments/assets/c729edc8-f66d-431e-8384-164476ab515f)
4)
Replace e with * in Customer Name (cname)
SELECT cus_id, REPLACE(cname, 'e', '*') AS ModifiedName, orders, amount
   FROM customer;
![Screenshot 2024-11-04 194940](https://github.com/user-attachments/assets/7e16a919-721d-401a-b729-eb56c6b89145)
5)Repeat orders 3 times
SELECT cus_id, cname, REPEAT(orders, 3) AS RepeatedOrder, amount
   FROM customer;
![Screenshot 2024-11-04 195126](https://github.com/user-attachments/assets/04bd0355-19f4-4f2d-8d52-1131a799909b)






   
   

  
   