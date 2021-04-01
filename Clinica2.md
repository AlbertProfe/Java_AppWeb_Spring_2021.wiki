# Clinica2

Now we are studying an intro to teacher <> course <> student relationship many to many, we are developing more and more course and teacher classes. We have got 11 classes because we have added one more class: **Doctor**, so far we will not use Doctor class.

We add a new static method to test: **testObjectsCourse**

###  public static void testObjectsCourse()
let's create and test some teacher and course objects to study casting and how reference-variable and object work at compilation time and running time
	

1. Clinica.java
1. Course.java
1. Doctor.java
1. Employee.java
1. MainApplication.java
1. MyDate.java
1. Person.java
1. Student.java
1. Teacher.java
1. Test.java
1. Utilities.java

![Clinica2](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinic2.1.png)

###  public Class Teacher()

Teacher's fileds: 
[public Class Teacher](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/Clinica2/src/clinica/Teacher.java)

Constructor: `super`**send up** six parameters, five to Employee's constructor (`salaryEmployee`) and then from that spot `Employee` (name, day, month, year, basicSalary), five to Person's constructor. Once Employee's constructor and Person's constructor have created the object, just then they return to Teacher's constructor to make the rest of the job: `this.paymentPerCourse` and create the `ArrayList courses`
![teacher](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_.png)

![teacher_constructor](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_constructor.png)

![teaccher_course](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_course.png)

![teacher_getsalary](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_getsalary.png)

![teaccher_gettersettersalary](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_gettersettersalary.png)

![teaccher_tostring](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/teaccher_tostring.png)

`public class Teacher extends Employee{`
	`private ArrayList<Course> courses;`
	`private double paymentPerCourse;`
	`private double salaryAsTeacher = 0.0;`
	
	`public Teacher() {`
		`super();`
		
	`}`
	`public Teacher(String name, int day, int month, int year,`
                `double basicSalary, double salaryEmployee,double paymentPerCourse) {`
		`super(name, day, month, year, basicSalary, salaryEmployee);`
		`this.paymentPerCourse = paymentPerCourse;`
		`this.courses = new ArrayList<Course>();`
		
	`}`
	`public Teacher(String name, int height, int weigth) {`
		`super(name, height, weigth);`
		`// TODO Auto-generated constructor stub`
	`}`
		
	`@Override`
	`public double getSalary () {`
		`return this.getSalaryAsTeacher() + basicSalary + salaryEmployee;`
	`}`
	
	`public void addCourse (Course course) {`
		`this.courses.add(course);`
		`//setSalaryAsTeacher();`
	`}`
	
	`public void removeCourse (Course course) {`
		`this.courses.remove(course);`
		`//setSalaryAsTeacher();`
	`}`
	`public ArrayList<Course> getCourses() {`
		`return courses;`
	`}`
	
	`public double getSalaryAsTeacher() {`
		`setSalaryAsTeacher();`
		`return salaryAsTeacher;`
	`}`
	
	`public void setSalaryAsTeacher() { `
		  `this.salaryAsTeacher = this.courses.size() * this.paymentPerCourse;`
	`}`
	
	`@Override`
	`public String toString() {`
		`return "Teacher" + super.toString()`
				`+ "\n number of courses: " + this.getCourses().size()`
				`+ "\n [courses=" + courses + " ]"`
				`+ "\n paymentPerCourse: " + paymentPerCourse`
				`+ "\n salaryAsTeacher: " + paymentPerCourse * this.getCourses().size() `
				`+ "\n salary Total: " + this.getSalary();`
	`}`
	
	`//... getters and setters`
	
	
`}`
