Welcome to the ICSE wiki!
![image](https://github.com/hero65100/ICSE/assets/152681727/bd699a9b-23ca-4260-9c7f-37d068fd750b)







``` java
import java.util.*;
public class Bank {
	private void x(int p, int r, int n, char op) {
		switch(op){
		case 'i': double a=p*Math.pow((1+(r/100.0)),n);
				System.out.println("Term deposit: "+a);
				break;
		case '2': double h=((p*n)+(p*n*(n+1.0)))/(2.0*r)/(100.0*1.0)/12.0;
		System.out.println("Recurring deposit: "+h);
		break;
		default:System.out.println("Error");
		break;
		}
		
	}
	public static void main(String[] args) {
		Scanner sc= new Scanner(System.in);
		System.out.println("Enter option:i.For term deposit - ii.For recorring deposit");
		char op=sc.next().charAt(0);
		System.out.println("Enter p,r,n");
		int p=sc.nextInt();
		int r=sc.nextInt();
		int n=sc.nextInt();
		Bank obj=new Bank();
		obj.x(p,r,n,op);
	}

	

}

```
![image](https://github.com/hero65100/ICSE/assets/152681727/de5ab52f-bdd8-46e8-afd5-4bf26c9d48d8)

``` java
import java.util.*;
public class Series {
	public static void main(String[]args){
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter 'a' ");
		int a=sc.nextInt();
		System.out.println("Enter 'n' ");
		int n=sc.nextInt();
		double s=0;
		for(int i=1;i<=n;i++){
			if(i%2==0)
				s=s-(Math.pow(a,i)/i);
			else
				s=s+(Math.pow(a,i)/i);
		}
		System.out.println("The sum = "+s);
	}
}
```

```java
import java.util.*;
public class Series2 {
	public static void main(String[]args){
		Scanner sc=new Scanner(System.in);
		System.out.println("Enter 'n' ");
		int n=sc.nextInt();
		int s=1;
		for(int i=1;i<=n;i++){
			s=s+i;
		}
		System.out.println("sum series = "+s);
	}
}
```
Function overloading program 
```java
import java.util.*;
class Poly{
   void polygon(int n,char ch){
        for(int i=1;i<=n,i++){
           for(int j=1;j<=n;j++){
              SOP(ch);
            }
            SOPln();
         }
    }
    void polygon(int x; int y){
         for(int i=1;i<=y;i++){
           for(int j=1;j<=x;j++){
              SOP("@");`
            }
         }
     }
     void polygon(){
          for(int i=1;i<=4;i++){
             for(int j=1;j<i;j++){
                 SOP("*");
              }
              SOPln();
           }
     }
     public class static void main(String[]args){
         Scanner sc=new Scanner(System.in);
         Poly obj=new Poly();
         System.out.println("Enter value of n and character"):
         int n=sc.nextInt();
         char ch=sc.next().charAt(0);
         System.out.println("Enter the value of x & y");
         int x=sc.nextInt();
         int y=sc.nextInt();
         obj.polygon(n,ch);
         obj.polygon(x,y);
         obj.polygon();
     }
}
```

Twisted Prime number
```java
public class TwistedPrimeNo {
	static boolean primeCheck(int i){
		for(int j=2;j<=Math.sqrt(i);j++){
			if(i%j==0){
				return false;
			}
		}
		return true;
	}
	
	public static void main(String[] args) {
		for(int i=1;i<=100;i++){
			int no=i;
			int sum=0;
			int n=i;
			while(n!=0){
				int rev=n%10;
				sum=sum*10+rev;
				n=n/10;
			}
			int revno=sum;
			if(primeCheck(no)&&primeCheck(revno)){
				System.out.println(no+" is a twisted prime number");
			}
			else{
				System.out.println(no+" is not a twisted prime number");
			}
		}

	}

}
```

Write  a program to print n terms of series 1,(1+2),(1+2+3),......
```java
import java.util.*;
public class Siri2 {
	public static void main(String[]args){
		Scanner sc=new Scanner(System.in);
		System.out.println("Enter n");
		int n=sc.nextInt();
		for(int i=1;i<=n;i++){
			int sum=0;
			for(int j=1;j<=i;j++){
				sum=sum+j;
			}
			System.out.print(sum+",");
		}
	}
}
```