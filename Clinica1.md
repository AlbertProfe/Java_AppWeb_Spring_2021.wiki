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

### Basic model
Just inherence with two branches: student / employee
![Clinica1.1](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinica1.1.png)

### Simple model
Just inherence with two branches and one more deep level from employee: student / employee-teacher
![Clinica1.1.1](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinica1.1.1.png)



### Linked model
With courses that link employee-teacher and student (_we will study next weeks many-to-many relationships_)
![Clinica1](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/clinica1.png)



### public Class Utilities


> We also create a `Utilities Class` just to be able to **store and be called** `static methods` that solve particular situations like printing arrays. These `static methods` will be reusable from many spots of the program many times as we need.

[Utilities Class](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/Clinica1/src/clinica/Utilities.java)


![Utlities](https://github.com/AlbertProfe/Java_AppWeb_Spring_2021/blob/master/images/utilities.png)