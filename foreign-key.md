CREATE TABLE product (
    prod_id INT PRIMARY KEY,
    prod_name VARCHAR(30),
    category VARCHAR(30),
    price INT
);

INSERT INTO product VALUES (1, 'phone', 'electronics', 50000);
INSERT INTO product VALUES (2, 'laptop', 'electronics', 2500000);
INSERT INTO product VALUES (3, 'airpods', 'accessories', 7000);
INSERT INTO product VALUES (4, 'monitor', 'electronics', 20000);
INSERT INTO product VALUES (5, 'mouse', 'accessories', 3500);
INSERT INTO product VALUES (6, 'headphones', 'accessories', 500);
INSERT INTO product VALUES (7, 'charger', 'accessories', 800);
INSERT INTO product VALUES (8, 'wireless speaker', 'audio', 2500);

CREATE TABLE customer (
    cus_id INT PRIMARY KEY,
    cname VARCHAR(70),
    prod_id INT,
    amount INT,
    FOREIGN KEY (prod_id) REFERENCES product(prod_id)
);

INSERT INTO customer VALUES (1, 'swea', 1, 50000);
INSERT INTO customer VALUES (2, 'Laks', 2, 2500000);
INSERT INTO customer VALUES (3, 'mity', 3, 7000);
INSERT INTO customer VALUES (4, 'mogz', 4, 20000);
INSERT INTO customer VALUES (5, 'Suba', 5, 3500);
INSERT INTO customer VALUES (6, 'deepa', 6, 500);
INSERT INTO customer VALUES (7, 'mythra', 7, 800);
INSERT INTO customer VALUES (8, 'nadhu', 8, 2500);
![Screenshot 2024-11-04 213944](https://github.com/user-attachments/assets/dec239fa-6e6e-4e12-b52c-eaac35544b7c)
