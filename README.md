# SumArray
the input values like in (2,{5,7})
import java.util.Scanner;

public class SumArray {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String input = sc.nextLine();

        int start = input.indexOf('{');
        int end = input.indexOf('}');

        String[] numbers = input.substring(start + 1, end).split(",");

        int sum = 0;

        for (String num : numbers) {
            sum += Integer.parseInt(num.trim());
        }

        System.out.println(sum);

        sc.close();
    }
}
