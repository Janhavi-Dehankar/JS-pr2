# JS-pr2
this is java stack practical 2
Code:
1.
class Employee {
void calculateSalary() {
System.out.println("Employee salary is calculated.");
}
}
class Manager extends Employee {
void calculateSalary() {
System.out.println("Manager Salary: Rs. 80,000 per month");
}
}
class Programmer extends Employee {
void calculateSalary() {
System.out.println("Programmer Salary: Rs. 60,000 per month");
}
}
public class pr2_1 {
public static void main(String[] args) {
Employee e1 = new Manager(); Employee e2 = new Programmer();
System.out.println("Employee Salary Details:");
e1.calculateSalary(); e2.calculateSalary();
}
}

2.
abstract class Shape {
abstract void calculateArea(); void display() {
System.out.println("This is a shape.");
}
}
class Circle extends Shape {
void calculateArea() { double radius = 5;
double area = 3.14 * radius * radius;
System.out.println("Area of Circle: " + area);
}
}
class Rectangle extends Shape { void calculateArea() {
double length = 10; double breadth = 5;
double area = length * breadth;
System.out.println("Area of Rectangle: " + area);
}
}
public class pr2_2 {
public static void main(String[] args) { Shape s;
s = new Circle(); s.display(); s.calculateArea();
s = new Rectangle(); s.display(); s.calculateArea();
}
}
