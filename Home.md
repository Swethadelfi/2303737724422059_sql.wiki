1)CREATE TABLE Customer(
id INT PRIMARY KEY,
name VARCHAR(200),
amount DECIMAL(6,2)
);
![Screenshot 2024-11-03 211552](https://github.com/user-attachments/assets/bb7630e7-47b4-4dbb-864d-09986b2f6c26)


2)CREATE TABLE customer(
id INT PRIMARY KEY,
name VARCHAR(30),
amount DECIMAL(3,2)
);

insert into customer values(1,"Swea",100.00);
insert into customer  values(2,"Laks",121.50);
insert into customer  values(3,"Saira",180.00);
insert into customer  values(4,"Sri",120.50);
![Screenshot 2024-11-03 222642](https://github.com/user-attachments/assets/106b8d29-d58c-430b-b902-1d6dcb320303)


3)insert into customer (id,name) values(5,"Jai");
![Screenshot 2024-11-03 223525](https://github.com/user-attachments/assets/fa9d32a0-7010-40df-9462-4384312d78a3)


4)select * from customer;
select id,name FROM customer;
alter table  customer ADD orders VARCHAR(70);
![Screenshot 2024-11-03 224327](https://github.com/user-attachments/assets/a28671da-5e88-46c5-aa5b-9ff9b9e2885d)

5)create table customer(
  cus_id INT PRIMARY KEY,
  cname VARCHAR(70),
  orders VARCHAR(30),
  amount INT
  );
insert into customer values(1,"swea","phone",50000);
insert into customer values(2,"Laks","laptop",2500000);
insert into customer values(3,"mity","airpods",7000);
insert into customer values(4,"mogz","monitor",20000);
insert into customer values(5,"Suba","mouse",3500);
insert into customer values(6,"dinesh","headphones",500);
insert into customer values(7,"mythra","charger",800);
insert into  customer  values(8,"nadhu","wireless speaker",2500);
![Screenshot 2024-11-03 230401](https://github.com/user-attachments/assets/d3138054-af9b-4c71-bd2a-0adef2a30aa0)


6)select * from customer where cname="mity";
select * from  customer where cname<>"mity";
![Screenshot 2024-11-03 230606](https://github.com/user-attachments/assets/e8c213c5-052b-4984-8227-e6b8bdafff64)


7)select * from customer where amount>200;
select * from customer where amount<50000 AND orders="airpods";
![Screenshot 2024-11-03 230945](https://github.com/user-attachments/assets/bc4acd6b-3bd4-4683-b341-ded6160a482a)

8)select * from customer where orders IN ("headphones","phone");
![Screenshot 2024-11-03 231257](https://github.com/user-attachments/assets/b9bfa9c2-3419-4085-97ea-7cf4d9f79731)

9)select * from customer where orders NOT IN ("headphones","phone","monitor");
![Screenshot 2024-11-03 231535](https://github.com/user-attachments/assets/20fe39b3-2dd8-419a-9df1-51f6ea6bef41)

10)select * from customer where amount BETWEEN 500 and 50000;
![Screenshot 2024-11-03 231852](https://github.com/user-attachments/assets/c4db59d5-fa39-4d97-b201-dab13cb71cf2)

11)select * from customer where cname like 'S%';
![Screenshot 2024-11-03 232118](https://github.com/user-attachments/assets/89bce674-8e18-471c-8eac-9bb472dccdfb)

12)select * from customer where cname  not like 'S%';
![Screenshot 2024-11-03 232310](https://github.com/user-attachments/assets/67f9f9b3-1ac3-4ef8-8991-e5a7cc8ad153)

13)select * from customer where cname like '%i%';
![Screenshot 2024-11-03 232617](https://github.com/user-attachments/assets/d7ab13f6-1c71-4a90-b382-aedc2a5ef053)

14)select * from customer where cname like '__S%';
![Screenshot 2024-11-03 232914](https://github.com/user-attachments/assets/70af33cf-2d4f-4bb6-aac1-cab935a4aaa0)

15)
