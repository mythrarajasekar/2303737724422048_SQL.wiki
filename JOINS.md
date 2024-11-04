CREATE TABLE Teams ( TeamID INT PRIMARY KEY, TeamName VARCHAR(50) );

CREATE TABLE Members ( MemberID INT PRIMARY KEY, MemberName VARCHAR(50), TeamID INT, FOREIGN KEY (TeamID) REFERENCES Teams(TeamID) ); INSERT INTO Teams (TeamID, TeamName) VALUES (1, 'Design'), (2, 'Development'), (3, 'Sales'); INSERT INTO Members (MemberID, MemberName, TeamID) VALUES (1, 'Ravi', 1), (2, 'Anjali', 2), (3, 'Kiran', NULL), (4, 'Sara', 1);

SELECT * FROM Members; SELECT * FROM Teams;

![image](https://github.com/user-attachments/assets/92a875fb-ad36-4f9c-b32c-515b319969b8)

![image](https://github.com/user-attachments/assets/87ebaa1b-b3c2-4fae-a2c6-54d398579006)

## INNER JOIN

SELECT Members.MemberID, Members.MemberName, Teams.TeamName FROM Members INNER JOIN Teams ON Members.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/b9f187af-0354-48c5-883f-7fdba91ab9bd)

## LEFT JOIN

SELECT Members.MemberID, Members.MemberName, Teams.TeamName FROM Members LEFT JOIN Teams ON Members.TeamID = Teams.TeamID;

![image](https://github.com/user-attachments/assets/ad1c9925-6660-4d79-a777-1247c00533f9)

## RIGHT JOIN

![image](https://github.com/user-attachments/assets/15526338-979f-4a91-bc74-4e89c87fc84f)

## EXPLANATION

INNER JOIN: Returns rows with matching values in both tables.

LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.

RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.

FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.

