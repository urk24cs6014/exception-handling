# exception-handling
Aim 
To develop a Java program that demonstrates exception handling using try, catch, throw, throws, finally, and user-defined exceptions by validating student details and calculating average marks.

import java.util.Scanner;

// User Defined Exceptions
class LengthException extends Exception {
    public LengthException(String msg) {
        super(msg);
    }
}

class FailedException extends Exception {
    public FailedException(String msg) {
        super(msg);
    }
}

class NotFirstClassException extends Exception {
    public NotFirstClassException(String msg) {
        super(msg);
    }
}

// Student Class
class Student {
    String name;
    int m1, m2, m3;

    public Student(String name, int m1, int m2, int m3) {
        this.name = name;
        this.m1 = m1;
        this.m2 = m2;
        this.m3 = m3;
    }

    public void evaluate() throws LengthException, FailedException, NotFirstClassException {

        // Check Name Length
        if (name.length() > 7) {
            throw new LengthException("Name length is greater than 7 characters!");
        }

        // Calculate Average
        double avg = (m1 + m2 + m3) / 3.0;

        // Check Result Conditions
        if (avg < 50) {
            throw new FailedException("Result: FAILED (Average < 50)");
        } else if (avg < 75) {
            throw new NotFirstClassException("Result: NOT FIRST CLASS (Average between 50 and 75)");
        } else {
            System.out.println("Result: FIRST CLASS with Average: " + avg);
        }
    }
}

// Main Class
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        try {
            System.out.print("Enter Student Name: ");
            String name = sc.nextLine();

            System.out.print("Enter Marks of Subject 1: ");
            int m1 = sc.nextInt();

            System.out.print("Enter Marks of Subject 2: ");
            int m2 = sc.nextInt();

            System.out.print("Enter Marks of Subject 3: ");
            int m3 = sc.nextInt();

            Student s = new Student(name, m1, m2, m3);
            s.evaluate();

        } catch (LengthException | FailedException | NotFirstClassException e) {
            System.out.println("Exception: " + e.getMessage());
        } finally {
            System.out.println("Evaluation Completed.");
        }

        sc.close();
    }
}
