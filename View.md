1)CREATE VIEW customer_orders AS
SELECT 
    c.cus_id, 
    c.cname, 
    c.orders, 
    c.amount, 
    p.prod_id, 
    p.prod_name, 
    p.category, 
    p.price 
FROM 
    customer c
JOIN 
    product p 
ON 
    c.orders = p.prod_name;
SELECT * FROM customer_orders;
![Screenshot 2024-11-04 211931](https://github.com/user-attachments/assets/47b51d01-71ed-4706-9cc3-5c59a85455c4)
