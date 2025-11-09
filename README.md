# dbms03
Emp( empId int ,empName varchar(10),empSal int ,empDeptId int)
Dept(deptId int, deptName varchar(10))
Set appropriate primary key and Foreign key.
1. Create table Emp(empID) and Dept(deptID).
2. Add Not Null constraint to empName.
3. Insert few Record.
4. Add Unique to deptLoc.
5. Add column deptloc varchar(10) to dept table.

✅ Step 1: Create Tables with Primary & Foreign Key
CREATE TABLE Dept (
  deptId    INT PRIMARY KEY,
  deptName  VARCHAR(10)
);

CREATE TABLE Emp (
  empId      INT PRIMARY KEY,
  empName    VARCHAR(10) NOT NULL,
  empSal     INT,
  empDeptId  INT,
  FOREIGN KEY (empDeptId) REFERENCES Dept(deptId)
);

✅ Step 2: Insert Records
sql
INSERT INTO Dept VALUES (1, 'IT');
INSERT INTO Dept VALUES (2, 'COMP');

INSERT INTO Emp VALUES (101, 'Rahul', 30000, 1);
INSERT INTO Emp VALUES (102, 'Sneha', 25000, 2);
INSERT INTO Emp VALUES (103, 'Amit', 28000, 1);
✅ Step 3: Add Column deptLoc to Dept 
alter table dept add dept_loc varchar(10);

✅ Step 4: Add Unique Constraint to deptLoc
ALTER TABLE Dept ADD CONSTRAINT unique_deptloc UNIQUE (deptLoc);

