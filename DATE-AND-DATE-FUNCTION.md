CREATE TABLE SessionAttendance (
    record_id INT PRIMARY KEY,
    attendee_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    attendance_status VARCHAR(10)
);

INSERT INTO SessionAttendance (record_id, attendee_name, attendance_status) 
VALUES 
    (1, 'Nina', 'Present'),
    (2, 'Rajesh', 'Absent'),
    (3, 'Rita', 'Present'),
    (4, 'Manoj', 'Absent'),
    (5, 'Sanjay', 'Present');

SELECT * FROM SessionAttendance;

![image](https://github.com/user-attachments/assets/43b0d6b1-b5a0-4c75-9d5c-00e6289c0d6b)

## EXPLANATION

1.DATE is used for date values (year, month, day). 2.The function used is CURRENT_DATE.