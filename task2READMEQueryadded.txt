1. Create an Entity-Relationship Diagram (ERD) showing entities, attributes, and relationships.

You may:
Hand-draw the ERD, and take a clear photo of the drawing.
OR use a digital tool (e.g., Figma, Canva, draw.io), and take a screenshot.

2. Save the image and place it in a “Task2” folder.

3. SQL Schema

Write CREATE TABLE statements for at least three entities, including:
- Primary keys (PK)
- Foreign keys (FK)
- Appropriate data types and NOT NULL constraints.

Please add your SQL query below AND add an explanation: 

(copy and paste SQL Query here)
Create table Owners(
	OwnerId int primary key,
	[name] varchar(100) not null,
	email varchar(50)
	);
Create table Employees(
	EmployeeId int primary key,
	OwnerId varchar(100),
	[name] varchar(100) not null,
	[role] varchar(75)
	);
Create Table Stores(
	Productsid int primary key,
	EmployeeId varchar(100),
	[name] varchar(50) not null,
	Email varchar(100)
	);
Create Table Merchendise(
	MerchId int primary key,
	[name] varchar(100) not null,
	price decimal(10,2),
	);


(add an explanation of your query here)


4. Save this file in a "Task2" folder along with your ERD diagram

5. For submission, commit and push your "Task2" folder with the two files to your GitHub.
