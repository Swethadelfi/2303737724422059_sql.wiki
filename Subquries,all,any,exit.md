1) Subquires
SELECT 
    cus_id, 
    cname, 
    amount 
FROM 
    customer 
WHERE 
    amount > (SELECT AVG(amount) FROM customer);
![Screenshot 2024-11-04 213040](https://github.com/user-attachments/assets/9e1cb8b6-1c57-4ebe-92e5-e8ea8ed2665b)
