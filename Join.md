1) Inner join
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
INNER JOIN 
    product p 
ON 
    c.orders = p.prod_name;
![Screenshot 2024-11-04 210422](https://github.com/user-attachments/assets/359dc78f-1de1-4928-bedc-ab6a0ad72c91)


2)left join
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
LEFT JOIN 
    product p 
ON 
    c.orders = p.prod_name;
![Screenshot 2024-11-04 210634](https://github.com/user-attachments/assets/26283b61-3985-4493-97eb-ab53f93fd800)
3)SELECT 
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
LEFT JOIN 
    product p 
ON 
    c.orders = p.prod_name;
![Screenshot 2024-11-04 211004](https://github.com/user-attachments/assets/1e62aff4-b55a-4b03-b57e-3653f71724e4)

