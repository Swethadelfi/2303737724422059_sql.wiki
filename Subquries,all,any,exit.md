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
2)all
![Screenshot 2024-11-04 215135](https://github.com/user-attachments/assets/513e87fb-ec51-4778-9c23-833dd2561d75)
3)any
![Screenshot 2024-11-04 215303](https://github.com/user-attachments/assets/2cac0757-c0dd-4099-a49e-6518b3134376)

4)exit
![Screenshot 2024-11-04 215459](https://github.com/user-attachments/assets/5a8ef69b-bfa4-4b34-bc51-4300cdf09c61)
