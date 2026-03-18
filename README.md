import java.util.Scanner;
class Main{
    static Scanner sc = new Scanner(System.in);
    public static void main (String[] args) 
    {
        System.out.print("student id:");
        int id =sc.nextInt();
        System.out.print("age:");
        int age =sc.nextInt();
        System.out.print("marks:");
        float marks =sc.nextFloat();
        System.out.println("\t\t\t students details");
        System.out.println("id:"+id);
        System.out.println("age:"+age);
        System.out.println("marks:"+marks);
        
    }
}
