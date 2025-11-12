# java-function
#this is only for the demo purpose
import java.util.*;
public class main{
    public static int fun(int a,int b,int c){//this is actually a function
        int sum=a+b+c;
        int average=sum/2;
        System.out.print("the average of a,b and c :"+average);
    return average; }
    //function end here
    public static void main(String args[]){
        Scanner sc=new Scanner(System.in);
        //for the value of a
        System.out.print("enter the vakue of a:");
        int a=sc.nextInt();
        //for the value of b
        System.out.print("enter the value of b:");
        int b=sc.nextInt();
        //for the value of c
        System.out.print("enter the value of c:");
        int c=sc.nextInt();
        //this is for the average of these coordinate a,b,c
        //here we call the function
        fun(a, b, c);
    }
}
