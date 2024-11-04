# GROUP BY
1)Total amount spent by each order type
SELECT orders, SUM(amount) AS total_amount
   FROM customer
   GROUP BY orders;
   
![Screenshot 2024-11-04 200856](https://github.com/user-attachments/assets/8cfb5b63-ccae-4381-851d-a128b72a0bf3)
2)Count of each type of order
SELECT orders, COUNT(*) AS order_count
   FROM customer
   GROUP BY orders;
   
![Screenshot 2024-11-04 201019](https://github.com/user-attachments/assets/d7a37fbb-ea19-40f6-b382-0b281a02289c)
3)Average amount spent by each order type
   SELECT orders, AVG(amount) AS average_amount
   FROM customer
   GROUP BY orders;
   
![Screenshot 2024-11-04 201131](https://github.com/user-attachments/assets/f5d1514d-b8b6-4693-967b-eccc16bc3ae7)
4)Minimum and maximum amount spent by each order type
SELECT orders, MIN(amount) AS min_amount, MAX(amount) AS max_amount
   FROM customer
   GROUP BY orders;
   
![Screenshot 2024-11-04 201248](https://github.com/user-attachments/assets/971f163d-9a5a-4570-9e15-d94a652ca0e0)
5)Total amount spent by each customer
SELECT cname, SUM(amount) AS total_spent
   FROM customer
   GROUP BY cname;
![Screenshot 2024-11-04 201426](https://github.com/user-attachments/assets/107e151a-0d1e-4aaa-b80f-602c987de91c)

# HAVING
1)Find order types with a total amount greater than 10,000
SELECT orders, SUM(amount) AS total_amount
   FROM customer
   GROUP BY orders
   HAVING SUM(amount) > 10000;
   
![Screenshot 2024-11-04 201611](https://github.com/user-attachments/assets/eb1af079-ce09-4cf5-bf89-1d771c53fb8e)
2)Get customers who have spent more than 5,000
SELECT cname, SUM(amount) AS total_spent
   FROM customer
   GROUP BY cname
   HAVING SUM(amount) > 5000;
![Screenshot 2024-11-04 201749](https://github.com/user-attachments/assets/d0f4f521-fa3c-46d7-9c90-0ccabfb12bc8)
3)Find order types where the average amount is less than 10,000
SELECT orders, AVG(amount) AS average_amount
   FROM customer
   GROUP BY orders
   HAVING AVG(amount) < 10000;
   
![Screenshot 2024-11-04 202120](https://github.com/user-attachments/assets/5b02723b-3893-4cb5-93a4-43fc7e9e629f)
4)customers who have spent less than 1,000

SELECT cname, SUM(amount) AS total_spent
   FROM customer
   GROUP BY cname
   HAVING SUM(amount) < 1000;
![Screenshot 2024-11-04 202250](https://github.com/user-attachments/assets/9f0d3ef0-fd19-4d0f-a087-bb538a4c0ec3)
















