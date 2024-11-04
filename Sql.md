1)CREATE TABLE student( r_no INT PRIMARY KEY, name VARCHAR(30), cgpa DECIMAL(3,2) );
![image](https://github.com/user-attachments/assets/c6d88226-0982-4258-8a8a-8018a68d157c)

2)ALTER TABLE student ADD department VARCHAR(5);
![image](https://github.com/user-attachments/assets/9b1219d2-5e3c-4f55-8e17-bb651f0d9c03)

3)ALTER TABLE student ADD age INT;
![image](https://github.com/user-attachments/assets/2b692108-6399-4745-ba57-ea55be49def0)

4)INSERT INTO student VALUES (1,"Akshaya",8.4,"csbs",18), (2,"Aanadh",8.7,"it",17), (3,"Dharshini",7.1,"cse",18), (4,"Oviya",8.6,"csbs",19), (5,"Priya",9.8,"aids",17), (6,"Shanthi",7.1,"cse",18);
![image](https://github.com/user-attachments/assets/1b86eba2-ec34-4644-9df8-5978ebeec1a0)

5)SELECT * FROM student; SELECT name,cgpa FROM student;
![image](https://github.com/user-attachments/assets/0b45f21d-6c0c-4a5f-a3a2-e6cc14e853ad)

6)SELECT cgpa FROM student WHERE cgpa>8.0; 
![image](https://github.com/user-attachments/assets/049bfceb-5776-4833-a5dc-ee6de24dadfb)

7)SELECT r_no,name,cgpa FROM student WHERE cgpa>8.0 AND department = 'csbs';
![image](https://github.com/user-attachments/assets/df3bf286-9822-47db-8c62-1d4cdda81ae1)

8)SELECT * FROM student WHERE department='csbs' OR department='cse'
![image](https://github.com/user-attachments/assets/bf4e56bc-ff97-424a-aa5c-e3f3a3c0cd7a)

9)SELECT * FROM student WHERE department NOT IN ('aids','it');
![image](https://github.com/user-attachments/assets/42ef74f5-8e6f-42d4-8d3e-961a31d0d04e)

10)SELECT * FROM student WHERE department IN ('aids','it');
![image](https://github.com/user-attachments/assets/6ddc77f2-2058-41c3-accd-2c7b260d0af3)

11)SELECT * FROM student WHERE age BETWEEN 18 AND 23;
![image](https://github.com/user-attachments/assets/dfd51653-09a1-4404-b1ee-11f0623bb6f9)

12)SELECT * FROM student WHERE age>18 or age<19; 
![image](https://github.com/user-attachments/assets/1251e107-0c09-40e5-b2d1-cd50f14a0c9c)

13)SELECT * FROM student WHERE name LIKE 'S%';
![image](https://github.com/user-attachments/assets/e050a44c-4c5c-4f06-adff-11b689b07d71)

14)SELECT * FROM student WHERE name LIKE 'A%';
![image](https://github.com/user-attachments/assets/aabf4fdb-571b-43dd-854f-74a690b72343)

15)UPDATE student SET department= "ece" WHERE department = "it";
![image](https://github.com/user-attachments/assets/345e211a-6f77-40e1-85a7-96331012d27a)

16)DELETE from student WHERE r_no = 5;
![image](https://github.com/user-attachments/assets/4f6a6370-fca1-4168-9aa0-0109ccc15c94)

17)