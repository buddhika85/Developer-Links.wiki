##  Basic SQL


CREATE DATABASE EmployeeManagement;
USE EmployeeManagement;

CREATE TABLE TBL_DEPARTMENT(
	DEPARTMENT_ID INT PRIMARY KEY IDENTITY(1,1),
	SHORTNAME VARCHAR(5),
	NAME NVARCHAR(50)
);


CREATE TABLE TBL_EMPLOYEE(
	EMPLOYEE_ID INT PRIMARY KEY IDENTITY(1,1),
	FIRST_NAME NVARCHAR(20) NOT NULL, 
	LASTNAME NVARCHAR(20) UNIQUE,
	SALARY DECIMAL(9,2) NOT NULL,
	DEPARTMENT_FID INT REFERENCES TBL_DEPARTMENT,
	PERMANENT CHAR(1) NOT NULL,
	CONSTRAINT permanentCheck CHECK(PERMANENT = 'Y' OR PERMANENT = 'N')
);

SELECT * FROM TBL_DEPARTMENT;
SELECT * FROM TBL_EMPLOYEE;

INSERT INTO TBL_DEPARTMENT VALUES ('eng', 'Engineering');
INSERT INTO TBL_DEPARTMENT VALUES ('mkt', 'Marketting');
INSERT INTO TBL_DEPARTMENT VALUES ('fin', 'Finance');
INSERT INTO TBL_DEPARTMENT VALUES ('bus', 'Business');

INSERT INTO TBL_EMPLOYEE VALUES ('John', 'Write', 5000.00, 1, 'Y' );
INSERT INTO TBL_EMPLOYEE VALUES ('Andrew', 'White', 4000.00, 2, 'Y' );
INSERT INTO TBL_EMPLOYEE VALUES ('Nick', 'Compton', 5000.00, 3, 'Y' );
INSERT INTO TBL_EMPLOYEE VALUES ('Mitch', 'Starc', 5000.00, 4, 'N' );
INSERT INTO TBL_EMPLOYEE VALUES ('James', 'Anderson', 3000.00, 1, 'N' );

--------------------------------------------------------------------------------------------------------------------------

**Generic Repository and Unit Of Work**

http://www.codeproject.com/Articles/990492/RESTful-Day-sharp-Enterprise-Level-Application

**Execute a stored procedure from Generic Repository **

// Executing a stored procedure
// Ref - http://stackoverflow.com/questions/27974080/using-generic-repository-and-stored-procedures
        public DbRawSqlQuery<TEntity> SQLQuery<TEntity>(string sql, params object[] parameters)
        {
            if (parameters != null)
            {
                return _context.Database.SqlQuery<TEntity>(sql, parameters);
            }
            else 
            {
                return _context.Database.SqlQuery<TEntity>(sql);
            }
        }

--------------------------------------------------------------------------------------------------------------------------

**MVC - sample date annotations**

public class EmployeeViewModel
    {
        public int EmployeeId { get; set; }
        [Required ]
        [Display(Name = "First name")]
        [DataType(DataType.Text)]
        public string Firstname { get; set; }
        [Required]
        [Display(Name = "Last name")]
        public string Lastname { get; set; }
        [Required]
        [DataType(DataType.Currency)]
        public decimal Salary { get; set; }

        [Required(ErrorMessage = "Please select whether employee is permanent or not")]
        [Display(Name = "Permenent")]
        public string PermanentChar { get; set; }           
        public string Permanent { get; set; }
        public IEnumerable<SelectListItem> PermenentSelectListItems { get; set; }

        //public virtual TBL_DEPARTMENT TBL_DEPARTMENT { get; set; }
               
        
        [Required(ErrorMessage = "Please select an employee department")]
        [Display(Name = "Department")]
        public Nullable<int> DepartmentId { get; set; }
        public IEnumerable<SelectListItem> DepartmentSelectListItems { get; set; }
        public string DepartmentName { get; set; }
    }
--------------------------------------------------------------------------------------------------------------------------