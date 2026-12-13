# striver_sheet_Pattern_Question
here are my striver sheet patterns codes

896. Pattern 1
Given an integer n. You need to recreate the pattern given below for any value of N. Let's say for N = 5, the pattern should look like as below:

*****

*****

*****

*****

*****

Print the pattern in the function given to you
class Solution {
    public void pattern1(int n) {
        for(int i=0;i<n;i++){
            for(int j=0;j<n;j++){
                System.out.print("*");
            }
              System.out.print("\n");
        }
    }
}
