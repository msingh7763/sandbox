# sandboxrt java.util.*;
import java.lang.*;
import java.io.*;

class Codechef
{
	public static void main (String[] args) throws java.lang.Exception
	{
	
		Scanner sc=new Scanner(System.in);
        String s=sc.nextLine();
        int k=sc.nextInt();
        int ans = lengthOfLongestSubstringKDistinct(s,k);
        System.out.println(ans);
	}
	
	public static int lengthOfLongestSubstringKDistinct(String s, int k) {
        if (s == null || s.length() == 0 || k <= 0) {
            return 0;
        }

        int result = 0;
        int left=0;
        Map<Character, Integer> freqMap = new HashMap<>();

        for (int right = 0; right < s.length(); right++) {
            char rightC = s.charAt(right);
            freqMap.put(rightC, freqMap.getOrDefault(rightC, 0) + 1);

            while (freqMap.size() > k) {
                char leftC = s.charAt(left);
                freqMap.put(leftC, freqMap.get(leftC) - 1);
                
                if (freqMap.get(leftC) == 0) {
                    freqMap.remove(leftC);
                }
                left++;
            }

            result = Math.max(result, right - left + 1);
        }

        return result;
    }
}


2n-1 row 2n sq -2n +1
