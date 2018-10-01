Condition Exercises:

1.Find largest number among 3 numbers

	int largest(int num1, int num2, int num3){
        int large = 0;
        
        if (num1 > num2 && num1 > num3)
            large = num1;
        else 
            if (num2 > num1 && num2 > num3)
                large = num2;
            else
                large = num3;
        
        return large;
    }
	
2.Find second largest number among 3 numbers

	int secondLarge(int num1, int num2, int num3){
        int large = 0;
        int secLarge = 0;
        
        if (num1 > num2 && num1 > num3){
            large = num1;
        } else {
            if (num2 > num1 && num2 > num3){
                large = num2;
            } else {
                large = num3;
            }
        }
        
        if (num1 == large){
            if (num2 > num3){
                secLarge = num2;
            } else {
                secLarge = num3;
            }
        } else {
            if (num2 == large){
                if (num1 > num3){
                    secLarge = num1;
                } else {
                    secLarge = num3;
                }
            } else {
                if (num1 > num2){
                    secLarge = num1;
                } else {
                    secLarge = num2;
                }
            }
        }
        return secLarge;    
    }
	
3.Print numbers from 1 to N, But if the number is multiple of 3 then print "FIZZ" and if the number is multiple of 5 then print "BUZZ". But if the number is multiple of both 3 and 5 then print only "FIZZBUZZ".
	
	void print(int num){
        for (int i = 1; i <= num; i++){
            if (i%3 == 0 && i%5 == 0){
                System.out.println("FIZZBUZZ");
            } else {
                if (i%3 == 0){
                    System.out.println("FIZZ");
                } else  {
                    if (i%5 == 0){
                        System.out.println("BUZZ");
                    } else {
                        System.out.println(i);
                    }
                }
            }
        }
    }

4.Check if a number is negative, positive or zero.
	
	String checkNum(int num){ 
		if (num < 0){
            return "Negative number";
		} else {
            if (num > 0){
                return "Positive number";
            } else {
                return "Zero";
            }
		}
    }

5.Check if a number is even or odd
	
	String checkNum(int num){
        if (num % 2 == 0){
            return "Even";
        } else {
            return "Odd";
        }
    }

6.Check if a year is leap year or not
	
	String checkYear(int year){
        if (year % 4 == 0 || year % 100 == 0){
            return "leap year";
	} else {
            return "not a leap year";
        }
    }

7.Find largest number among 7 numbers

	int largest(int n1, int n2, int n3, int n4, int n5, int n6, int n7){
        int arr[] = new int[7];
        arr[0] = n1;
        arr[1] = n2;
        arr[2] = n3;
        arr[3] = n4;
        arr[4] = n5;
        arr[5] = n6;
        arr[6] = n7;
        int large = 0;
        for (int i = 0; i < arr.length; i++){
            if (arr[i] > large){
                large = arr[i];
            }
        }
        return large; 
    }
		

Iteration Exercises:


1.Find largest number from an array of numbers

	int findLargest(int arr[]){
        int largest = 0;
        for (int i = 0; i < arr.length; i++){
            if (arr[i] > largest) {
                largest = arr[i];
            }
		}
        return largest;
    }

2.Find second largest number from an array of numbers

	int findSecLarge(int arr[]){
        int large = 0, secLarge = 0;
        for (int i = 0; i < arr.length; i++){
            if (arr[i] > large){
                secLarge = large;
                large = arr[i];
            } else {
                if (arr[i] > secLarge){
                    secLarge = arr[i];
                }
            }
        }
        return secLarge;
    }

3.Find if a number is present in an array of numbers

	String itsPresent(int num, int arr[]){
        String itsPres = "";
        for(int i = 0; i < arr.length; i++){
            if (i == num){
                itsPres = "It's present";
                break;
            } else {
                itsPres = "It's not present";
            }
        }
        return itsPres;
    }

4.Find number of occurrences of a number in an array of numbers

	int occurrence(int num, int arr[]){
        int count = 0;
		for (int i = 0; i < arr.length; i++){
            if (arr[i] == num){
                count++;
            }
		}
        return count;
    }

5.Find the number in an array of numbers with maximum occurrences

	int maxOccur(int arr[]){
        int num = 0, max = 0;
        
        for (int i = 0; i < arr.length; i++) {
            int count = 0;
            for (int j = 0; j < arr.length; j++) {
                if (arr[i] == arr[j]){
                    count++;
                }
            }
            if (count > max){
                max = count;
                num = arr[i];
            }
        }
        
        return num;
    }

6.Find number of spaces in a sentence

	int numSpaces(String sentence){
        int numSpace = 0;
		for (int i = 0; i < sentence.length(); i++){
            if (sentence.charAt(i) == ' '){
                numSpace++;
            }
		}
        return numSpace;
    }

7.Find number of words in a sentence

	int numWords(String sentence){
        int numWords = 1;
        if (sentence == null || sentence == " " || sentence == ""){
            numWords = 0;
        } else {
            for (int i = 0; i < sentence.length(); i++) {
                if (sentence.charAt(i) == ' '){
                    numWords++;
                }            
            }
        }
        return numWords;
    }

8.Replace all spaces in a sentence with underscore

	String replaceStr(String sentence){
        char str[] = new char[sentence.length()];
        
        for (int i = 0; i < sentence.length(); i++) {
            str[i] = sentence.charAt(i);
        }
        sentence = "";
        
        for (int i = 0; i < str.length; i++){
            if (str[i] == ' '){
                str[i] = '_';
            }
            sentence = sentence + str[i];
        }
        return sentence;
    }

9.Sort an array of numbers in ascending order
	
	int[] sortArr(int arr[]){
        int temp = 0;
        for (int i = 0; i < arr.length; i++){
            for (int j = i; j < arr.length; j++) {
                if (arr[j] < arr[i]){
                    temp = arr[i];
                    arr[i] = arr[j];
                    arr[j] = temp;
                }
            }
        }
        return arr;
    }

10.Find all even numbers from an array of numbers

	void evenNum(int arr[]){
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] % 2 == 0){
                System.out.println(arr[i]);
            }
        }
    }

11.Generate fibonacci series from 1 to N

	void fibonacci(int num){
        int num1 = 1, num2 = 0, num3;
        while (num1 < 20) {
            System.out.print(num1 + " ");
            num3 = num1 + num2;
            num2 = num1;
            num1 = num3;
        }
    }

12.Reverse a string

	String reverseStr(String str){
        String revStr = "";
        for (int i = str.length()-1; i >= 0; i--) {
            revStr += str.charAt(i);
        }
        return revStr;
    }

13.Convert numeric string value to number like "1234" -> 1234

	int convertStr(String numStr){
        int num = 0;
        
        for (int i = 0; i < numStr.length(); i++){
            switch (numStr.charAt(i)){
                case '1':
                    num = (num + 1) * 10;
                    break;
                case '2':
                    num = (num + 2) * 10;
                    break;
                case '3':
                    num = (num + 3) * 10;
                    break;
                case '4':
                    num = (num + 4) * 10;
                    break;
                case '5':
                    num = (num + 5) * 10;
                    break;
                case '6':
                    num = (num + 6) * 10;
                    break;
                case '7':
                    num = (num + 7) * 10;
                    break;
                case '8':
                    num = (num + 8) * 10;
                    break;
                case '9':
                    num = (num + 9) * 10;
                    break;
                case '0':
                    num = num * 10;
                    break;
            }
        }
        
        return num / 10;
    }
	
14.Find the maximum difference between two consecutive items in an array of numbers

	iint maxDiff(int arr[]){
        int max = 0;
        for (int i = 0; i < arr.length-1; i++){
            if (arr[i]+arr[i+1] > max){
                max = arr[i]+arr[i+1];
            }
        }
        return max;
    }

15.Count number of digits in a number
	
	int countDigits(int num){
        int count = 0;
        while (num > 0){
            num = num / 10;
            count = count + 1;
        } 
        return count;
    }

16.Calculate sum of digits in a number

	int sumDigits(int num){
        int sum = 0;
        
        while(num > 0){
            sum = sum + num % 10;
            num = num / 10;
        }
        return sum;
    }

17.Find sum of all odd numbers between 1 to N

	int sumOdd(int num){
        int sum = 0;
        for (int i = 1; i <= num; i++){
            if (i % 2 != 0){
                sum = sum + i;
            }
        }
        return sum;
    }

18.Swap first & last digit of a number

	int swapNum(int num){
        int count = 0, num2 = num;
        while (num2 > 0) {
            num2/=10;
            count++;
        }
        int arr[] = new int[count];
        for (int i = 0; i < count; i++) {
            arr[i] = num%10;
            num = (num - num%10) / 10;
        }
        num = arr[0];
        for (int j = arr.length-2; j > 0; j--) {
            num = num*10 + arr[j];
        }
        num = num*10 + arr[arr.length-1];
        return num;
    }

19.Check if an alphabet is vowel or consonant
	
	String checkLetter(char letter){
        switch (letter){
		case 'A':
		case 'E':
		case 'I':
		case 'O':
		case 'U':
		case 'a':
		case 'e':
		case 'i':
		case 'o':
		case 'u':
			return "vowel";
		default:
			return "consonant";
	}
    }

20.Reverse a number
	
	int reverseNum(int num){
        int revNum = 0;
        while (num > 0){
            revNum = revNum * 10 + num % 10;
            num = (num-(num % 10))/10;
        }
        return revNum;
    }


Star Pattern Exercises:

1.Square Star Pattern

	String square(int num){
        String stars = "";
        for (int i = 0; i < num; i ++){
            for (int j = 0; j < 5; j++) {
                stars = stars + "*";
            }
            stars = stars + "\n";
        }
        return stars;
    }
2.Hollow Square Star Pattern

	String hollowSquare(int num){
        String stars = "";
        for (int i = 1; i <= num; i++){
            for (int j = 1; j <= num; j++) {
                if (i == 1 || i == num || j == 1 || j == num){
                    stars = stars + "*";
                } else {
                    stars = stars + " ";
                }
            }
            stars = stars + "\n";
        }
        return stars;
    }

3.Hollow Square Star Pattern with Diagonal

	String diagonalSquare(int num){
        String stars = "";
        for (int i = 1; i <= num; i++){
            for (int j = 1; j <= num; j++) {
                if (i == j || i == 1 || i == num || j == 1 || j == num || i*2 == j || i/2 == j){
                    stars = stars + "*";
                } else {
                    stars = stars + " ";
                }
            }
            stars = stars + "\n";
        }
        return stars;
    }

4.Rhombus Star Pattern

	String rhombus(int num){
        String stars = "";
        int num2 = num;
        for (int i = 1; i <= num; i++){
            for (int k = 1; k < num2; k++){
                stars = stars + " ";
            }
            num2--;
                    
            for (int j = 1; j <= num; j++){
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

5.Hollow Rhombus Star Pattern

	String hollowRhombus(int num){
        String stars = "";
        int num2 = num;
        for (int i = 1; i <= num; i++){
            for (int j = 1; j <= num2; j++){
                stars += " ";
                
            }
            num2--;
            
            for (int j = 1; j <= num; j++) {
                if (i == 1 || i == num || j == 1 || j == num){
                    stars += "*";
                } else {
                    stars += " ";
                }
            }
            stars += "\n";
        }
        
        return stars;
    }

6.Mirrored Rhombus Star Pattern

	String mirroredRhombus(int num){
        String stars = "";
        int num2 = 0;
        for (int i = 1; i <= num; i++){
            for (int k = 1; k <= num2; k++){
                stars += " ";
            }
            num2++;
                    
            for (int j = 1; j <= num; j++){
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

7.Hollow Mirrored Rhombus Star Pattern

	String hollowMirroredRhombus(int num) {
        String stars = "";
        int num2 = 0;
        for (int i = 1; i <= num; i++){
            for (int k = 1; k <= num2; k++){
                stars += " ";
            }
            num2++;
            for (int j = 1; j <= num; j++){
                if (i == num || i == 1 || j == 1 || j == num)
                    stars += "*";
                else
                    stars += " ";
            }
            stars += "\n";
        }
        return stars;
    }

8.Right Triangle Star Pattern

	String rightAngle(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = 1; j <= i; j++){
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

9.Hollow Right Triangle Star Pattern

	String hollowRightAngle(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = 1; j <= i; j++){
                if (j == 1 || j == num || i == num || j == i)
                    stars += "*";
                else
                    stars += " ";
            }
            stars += "\n";
        }
        return stars;
    }

10.Mirrored Right Triangle Star Pattern

	String mirroredRightAngle(int num) {
        String stars = "";
        int num2 = num;
        for (int i = 1; i <= num; i++){
            for (int j = 1; j < num2; j++) {
                stars += " ";
            }
            num2--;
            
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            
            stars += "\n";
        }
        return stars;
    }

11.Hollow Mirrored Right Triangle Star Pattern
 
	String hollowMirroredRightAngle(int num) {
        String stars = "";
        int num2 = num;
        for (int i = 1; i <= num; i++){
            for (int j = 1; j < num2; j++) {
                stars += " ";
            }
            num2--;
            for (int j = 1; j <= i; j++) {
                if (j == i || j == 1 || j == num || i == num)
                    stars += "*";
                else
                    stars += " ";
            }
            stars += "\n";
        }
        return stars;
    }

12.Inverted Right Triangle Star Pattern

	String invertedRightAngle(int num) {
        String stars = "";
        for (int i = num; i >= 1; i--) {
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

13.Hollow Inverted Right Triangle Star Pattern

	String hollowInvertedRightAngle(int num) {
        String stars = "";
        for (int i = num; i >= 1; i--) {
            for (int j = 1; j <= i; j++) {
                if (i==j || j == num || j == 1 || i == num )
                    stars += "*";
                 else 
                    stars += " ";
            }
            stars += "\n";
        }
        return stars;
    }

14.Inverted Mirrored Right Triangle Star Pattern

	String invertedMirrored(int num) {
        String stars = "";
        int num2 = 0;
        for (int i = 0; i < num; i++){
            for (int j = 0; j  < num2; j++){
                stars +=  " ";
            }
            for (int j = num; j > i; j--){
                stars += "*";
            }
            num2++;
            stars += "\n";
        }
        return stars;
    }

15.Hollow Inverted Mirrored Right Triangle Star Pattern

	String hollowInvertedMirrored(int num) {
        String stars = "";
        int num2 = 0;
        for (int i = 0; i < num; i++){
            for (int j = 0; j  < num2; j++){
                stars +=  " ";
            }
            for (int j = num; j > i; j--){
                if ( i == 0 || i == 4 || j == num || j == i || j == i+1)
                    stars += "*";
                else
                    stars += " ";
            }
            num2++;
            stars += "\n";
        }
        return stars;
    }

16.Pyramid Star Pattern

	String pyramid(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = i; j < num; j++) {
                stars += " ";
            }
            for (int j = 1; j < i*2; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

17.Hollow Pyramid Star Pattern

	String hollowPyramid(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++){
            for (int j = i; j < num; j++) {
                stars += " ";                
            }
            for (int j = 1; j < i*2; j ++){
                if (i == 1|| i == num || j == 1 || j == i*2-1)
                    stars += "*";
                else
                    stars += " ";  
            }
            stars += "\n";
        }
        return stars;
    }

18.Inverted Pyramid Star Pattern

	String invertedPyramid(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = 1; j < i; j++) {
                stars += " ";
            }
            int num2 = i*2-1;
            for (int j = num2; j < num*2; j++) {
                stars += "*";
            }            
            stars += "\n";
        }
        return stars;
    }

19.Hollow Inverted Pyramid Star Pattern

	String hollowInvertedPyramid(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = 1; j <= i; j++) {
                stars += " ";
            }
            for (int j = i*2; j <= num*2; j++) {
                if (i == 1 || i == num || j == i*2 || j == num*2){ 
                    stars += "*";
                }else{
                    stars += " ";
                }
            }
            stars += "\n";
        }
        return stars;
    }

20.Half Diamond Star Pattern

	String halfDiamond(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        for (int i = num-1; i >= 1; i--) {
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }

21.Mirrored Half Diamond Star Pattern

	String mirroredHalfDiamond(int num) {
        String stars = "";
        for (int i = 1; i <= num; i++) {
            for (int j = i; j < num; j++) {
                stars += " ";
            }
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        for (int i = num-1; i >= 1; i--) {
            for (int j = i; j < num; j++) {
                stars += " ";
            }
            for (int j = 1; j <= i; j++) {
                stars += "*";
            }
            stars += "\n";
        }
        return stars;
    }