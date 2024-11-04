1)
CREATE TABLE product (
    prod_id INT PRIMARY KEY CHECK (prod_id > 0),  
    prod_name VARCHAR(30) NOT NULL,               
    category VARCHAR(30) NOT NULL,                
    price INT NOT NULL CHECK (price >= 0)         
);

-- Insert initial data
INSERT INTO product VALUES (1, 'phone', 'electronics', 50000);
INSERT INTO product VALUES (2, 'laptop', 'electronics', 2500000);
INSERT INTO product VALUES (3, 'airpods', 'accessories', 7000);
INSERT INTO product VALUES (4, 'monitor', 'electronics', 20000);
INSERT INTO product VALUES (5, 'mouse', 'accessories', 3500);
INSERT INTO product VALUES (6, 'headphones', 'accessories', 500);
INSERT INTO product VALUES (7, 'charger', 'accessories', 800);
INSERT INTO product VALUES (8, 'wireless speaker', 'audio', 2500);

![Screenshot 2024-11-04 205000](https://github.com/user-attachments/assets/8771b87c-0e8d-4b7c-8c01-173e27386e26)
![Screenshot 2024-11-04 205134](https://github.com/user-attachments/assets/b968451d-0c2a-46de-b09a-430ac11e9114)
