import java.util.*;

public class Solution {

    public static void main(String[] args) {
     Scanner sc = new Scanner(System.in);
        long N = sc.nextLong();

        int oddSum = 0;
        int evenSum = 0;
        int position = 1;

        while (N > 0) {
            int digit = (int)(N % 10);

            if (position % 2 == 1) {
                oddSum += digit;
            } else {
                evenSum += digit;
            }
             N /= 10;
            position++;
        }

        if (oddSum == evenSum) {
            System.out.println("BALANCED");
        } else {
            System.out.println("NOT BALANCED");
        }
    }
}