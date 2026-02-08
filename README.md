# secondlargest
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        
        if (sc.hasNextInt()) {
            int T = sc.nextInt();
            
            while (T-- > 0) {
                int A = sc.nextInt();
                int B = sc.nextInt();
                int C = sc.nextInt();
                int sl;
                
                if((A>=B && A<=C) || (A>=C && A<=B)){
                    sl=A;
                }
                else if((B>=C && B<=A) || (B>=A && B<=C)){
                    sl=B;
                }
                else{
                    sl=C;
                }
                System.out.println(sl);
           
            }
        }
        sc.close();
    }
}

          
