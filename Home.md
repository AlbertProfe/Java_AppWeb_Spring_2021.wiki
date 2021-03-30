Welcome to the Java_AppWeb_Spring_2021 wiki!

# Clinica

The first step to creating our exercise. Just 5 classes:

1. Clinica.java
1. MainApplication.java
1. MyDate.java
1. Person.java
1. Test.java


Test Class got two static methods to test: **testObjects** and **testConstructorMethod**

### public static void testObjects()
let's create and test some objects Person and Clinica and add Person Jose to Clinica as a Member

### public static void testConstructorMethod()
let's create and test some objects Person with the same ORDER arguments which may cause trouble at constructor so we will create two methods which will call the constructor and return and Person object
so: call method > method > call constructor > create object > method return object

![Clinica](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinic.png)

![Clinica](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinic0.1.png)



# Clinica1

Now we are going to add some complexity, so we will have got 10 classes. Two branches of inherence: student and employee, under employee we will be got two more classes: teacher and doctor.


Test got two more static methods to test: **testObjectsStudent** and **testUtilitiesInherence** and a new Utilities class with three new utilities: **printList**, **printListExtended** and **printListExtendedClassicArray**

### public static void testObjectsStudent()
let's create and test some student and Course Objects and add these courses to that student at courses ArrayList student's field
	 
### public static void testUtilitiesInherence()
let's create and test the inherence structure person > student  and person > employee and create new Class Utilities to home print utilities so we may study how array Person got all kind of objects


1. Clinica.java
1. Course.java
1. Employee.java
1. MainApplication.java
1. MyDate.java
1. Person.java
1. Student.java
1. Teacher.java
1. Test.java
1. Utilities.java

![Clinica1](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinica1.png)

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

# Clinica3

We finish this exercise refactoring (just a `while `and a `menu`) MainApp to resemble MVC and adding the last feature: test clinic.

### public static void testClinicaMembersArray() 
let's create and test finally clinic and members so members will be person, student, teacher, employee and doctor

We add a new static method to test: **testClinicaMembersArray**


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