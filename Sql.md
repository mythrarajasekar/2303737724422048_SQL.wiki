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

17)SELECT DISTINCT department FROM student;
![image](https://github.com/user-attachments/assets/c3229f53-2398-4a77-b134-c13db4ce407e)

18)SELECT * FROM student ORDER BY age;
![image](https://github.com/user-attachments/assets/eeb76e57-10be-45fe-8474-bdf437d4bc86)

19)SELECT * FROM student ORDER BY age DESC;
![image](https://github.com/user-attachments/assets/66280814-85ab-4841-8db1-fb5119eb0cf4)

20)SELECT * FROM student WHERE department="csbs" ORDER BY age DESC;
![image](https://github.com/user-attachments/assets/76f08280-7600-47b4-a4bf-bd2741e7d17f)

21)SELECT * FROM student ORDER BY (CASE department WHEN 'csbs' THEN 1 WHEN 'cse' THEN 2 WHEN 'aids' THEN 3 WHEN 'ece' THEN 4 ELSE 100 END);
![image](https://github.com/user-attachments/assets/75f987c0-cb6e-4e11-a09f-56a4ee1f7f9a)

22)SELECT COUNT(*) FROM student;
![image](https://github.com/user-attachments/assets/f1c4fd34-15c2-4c3d-86ad-c02fde86cac6)

23)SELECT AVG(cgpa) FROM student;
![image](https://github.com/user-attachments/assets/65dcab4e-deab-4d69-b72d-2dec33fff653)

24)SELECT SUM(cgpa) FROM student;
![image](https://github.com/user-attachments/assets/76ebaabf-a53d-44b4-81ef-4ee42542dcdb)

25)SELECT MIN(cgpa) FROM student;
![image](https://github.com/user-attachments/assets/637d1246-4097-4887-b600-d47a4b4db63b)

26)SELECT MAX(cgpa) FROM student;
![image](https://github.com/user-attachments/assets/759930ad-aef4-4ecd-a45d-7e78a421570a)

27)SELECT name,CONCAT(cgpa,"%") FROM student;
![image](https://github.com/user-attachments/assets/52ceb338-56b0-431b-a1f8-139639f817c8)

28)ALTER TABLE student ADD COLUMN native;
![image](https://github.com/user-attachments/assets/6e03bbb6-7f10-4982-b4e7-4946d471d27a)

29)UPDATE student SET native="salem" WHERE r_no= 1; UPDATE student SET native="trichy" WHERE r_no= 2; UPDATE student SET native="namakkal" WHERE r_no= 3; UPDATE student SET native="t_gode" WHERE r_no= 4; UPDATE student SET native="salem" WHERE r_no= 6;
![image](https://github.com/user-attachments/assets/11f3fd9c-8b3e-4e46-acd3-8023e5c469b9)

30)SELECT department,FORMAT(AVG(cgpa),0) CGPA FROM student GROUP BY department;
![image](https://github.com/user-attachments/assets/51f9f4f9-8d80-4223-bb7e-8e91bd7a16fb)

31)SELECT department,COUNT(r_no) count FROM student GROUP BY department
![image](https://github.com/user-attachments/assets/72cb6c57-69eb-45ef-b600-88409feb3ae2)

32)SELECT * FROM student WHERE name LIKE '__A%';
![image](https://github.com/user-attachments/assets/f38c0d25-e1cc-4228-8fa0-c66568eea652)

33)SELECT * FROM student WHERE name LIKE 'O % a';
![image](https://github.com/user-attachments/assets/9533e1cc-9104-4fa1-87ed-9613e42cf488)

34)SELECT department,COUNT(r_no) AS count FROM student GROUP BY department HAVING COUNT(r_no)>1;
![image](https://github.com/user-attachments/assets/986ab381-d867-47cd-97d6-f31ee0255e66)

35)SELECT department,COUNT(r_no) AS count FROM student GROUP BY department HAVING COUNT(r_no)>1 ORDER BY department;
![image](https://github.com/user-attachments/assets/c2c267bc-19d8-4b8d-8ee1-631eb8f71ee5)

36)SELECT department,COUNT(r_no) AS count FROM student WHERE age>19 GROUP BY department HAVING COUNT(r_no)>1 ORDER BY COUNT(r_no) DESC;
![image](https://github.com/user-attachments/assets/7115305e-cec2-42af-a4cb-fa6dde2285f6)

37)CHECK age=18 WHERE name='Akshaya';
![image](https://github.com/user-attachments/assets/8fbd2d09-735a-404f-83a1-86cd2987157e)

38)CREATE TABLE branch ( branch_id INT PRIMARY KEY, br_name VARCHAR(30) NOT NULL, adrs VARCHAR(200) );
![image](https://github.com/user-attachments/assets/e972245e-0073-42a0-a33c-96c90df246c4)

39)CREATE TABLE students ( r_no INT PRIMARY KEY, name VARCHAR(30), department VARCHAR(5), age INT, branch_id INT, CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));
![image](https://github.com/user-attachments/assets/c9cb81a0-a18b-471b-852b-71fe498b787e)

40)drop table student;
![image](https://github.com/user-attachments/assets/e8713e72-231c-4d4f-95aa-2a034438942b)

41)CREATE TABLE student ( r_no INT PRIMARY KEY, name VARCHAR(30), department VARCHAR(5), age INT, branch_id INT, CONSTRAINT FK_branchId FOREIGN KEY(branch_id) REFERENCES branch(branch_id));
![image](https://github.com/user-attachments/assets/4c7bb21d-25ed-49b9-ae9d-9526bc9cfe50)

42)INSERT INTO branch VALUES(1,"Chennai","16 ABC Road"); INSERT INTO branch VALUES(2,"Coimbatore","120 15th Block"); INSERT INTO branch VALUES(3,"Mumbai","25 XYZ Road"); INSERT INTO branch VALUES(4,"Hydrabad","32 10th Street");
![image](https://github.com/user-attachments/assets/744cb0fd-f8bc-488e-a222-127133d34894)

43)INSERT INTO Students VALUES(1,'Aarthi','ECE',1000000,2); INSERT INTO Students VALUES(2,'dhivya','CSE',2500000,2); INSERT INTO Students VALUES(3,'prema','AIDS',2000000,1); INSERT INTO Students VALUES(4,'dharsha','AIDS',1300000,2); INSERT INTO Students VALUES(5,'kavya','CSBS',2000000,3); INSERT INTO Students VALUES(6,'vidhu','CSE',3000000,1); INSERT INTO Students VALUES(7,'Abdul','CSBS',2000000,1); INSERT INTO Students VALUES(8,'Ramya','IT',1000000,2); INSERT INTO Students VALUES(9,'naveena','CSBS',8000000,3); INSERT INTO Students VALUES(10,'Arvind','CSE',2800000,3); INSERT INTO Students VALUES(11,'Akil','IT',1000000,1); INSERT INTO Students VALUES(12,'abi','ECE',2200000,1); INSERT INTO Students VALUES(13,'shalini','IT',2100000,2); INSERT INTO Students VALUES(14,'Vidya','ECE',2200000,NULL); INSERT INTO Students VALUES(15,'nisha','IT',2100000,NULL);
![image](https://github.com/user-attachments/assets/cdbdde07-f1be-4840-8d99-2f2c546c5ab2)

44)SELECT * FROM students Limit 5;
![image](https://github.com/user-attachments/assets/4b95e948-db21-43ec-ae3e-41b451556f3e)

45)SELECT * FROM Branch;
![image](https://github.com/user-attachments/assets/709367ae-3a1f-4873-8e5a-73fcd1eb49ad)

46)SELECT students.r_no, students.name, students.department,branch.br_name FROM students INNER JOIN branch ON students.branch_id=branch.branch_id ORDER BY r_no;
![image](https://github.com/user-attachments/assets/29025fb3-3013-4d00-ae99-ed5b876e2a35)

47)SELECT students.r_no,students.name,students.department,branch.br_name FROM students,branch WHERE students.branch_id=branch.branch_id ORDER BY r_no;
![image](https://github.com/user-attachments/assets/1dfc59df-5a08-49b0-b567-d0aef015984a)

48)SELECT s.r_no,s.name,s.department,b.br_name FROM students AS s INNER JOIN branch AS b ON s.branch_id=b.branch_id ORDER BY s.r_no;
![image](https://github.com/user-attachments/assets/4bc9e426-aee2-4829-a999-fea278b6ab92)

49)SELECT students.r_no, students.name, students.departmenr,branch.br_name FROM students RIGHT JOIN branch ON students.branch_id=branch.branch_id ORDER BY r_no;
![image](https://github.com/user-attachments/assets/c0097233-e995-4a57-ab2f-7f7b5edf3d88)

50)SELECT students.r_no, students.name, students.department,branch.br_name FROM students LEFT JOIN branch ON students.branch_id=branch.branch_id ORDER BY r_no;
![image](https://github.com/user-attachments/assets/0be91901-4c49-46f9-87b5-401b33234948)

51)SELECT students.r_no, students.name, students.department,branch.br_name FROM students CROSS JOIN branch;
![image](https://github.com/user-attachments/assets/45595ada-0c35-4866-8df8-4118ce87b63e)

52)SELECT * FROM branch UNION SELECT * FROM students;
![image](https://github.com/user-attachments/assets/3da112b4-925c-4821-9076-a0089dcc4053)

53)SELECT branch_id,br_name FROM branch WHERE EXISTS ( SELECT * FROM students WHERE department="ECE" AND branch.branch_id = students.branch_id)
![image](https://github.com/user-attachments/assets/961d60ee-1c69-419d-936a-075092f26a90)

54)SELECT * FROM branch UNION ALL SELECT * FROM students;
![image](https://github.com/user-attachments/assets/7972b289-74db-4218-8c6f-d2ff91f10496)

55)SELECT * FROM students WHERE branch_id <> ALL ( SELECT branch_id FROM branch WHERE br_name IN ("Chennai","Mumbai"));
![image](https://github.com/user-attachments/assets/c41cb83b-2040-4aff-b311-00133050bb84)

56)CREATE VIEW stud AS SELECT students.r_no,students.name,students.department,branch.br_name FROM students INNER JOIN branch ON students.branch_id=branch.branch_id ORDER BY r_no;
![image](https://github.com/user-attachments/assets/327388d0-56c2-4553-87a3-babf2c7abe96)

57)SELECT * FROM stud;
![image](https://github.com/user-attachments/assets/aa8640d9-ad55-4f8f-9959-2a2bb0abf126)

58)DROP VIEW stud;
![image](https://github.com/user-attachments/assets/811424e6-af94-44b1-88db-fe5522715ae4)

59)CREATE OR REPLACE VIEW stud AS SELECT students.r_no,students.name,students.department,branch.br_name FROM students INNER JOIN branch ON students.branch_id=branch.branch_id;
![image](https://github.com/user-attachments/assets/5e06c1ad-10ab-464f-9747-d862f30b7c27)

60)DROP TABLE Student;
![image](https://github.com/user-attachments/assets/881a66ef-c38c-4b1e-89fc-7b14049e4bd6)
