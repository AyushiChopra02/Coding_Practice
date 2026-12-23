class Solution {
    public long appealSum(String s) {
        int[] last = new int[26];
        Arrays.fill(last, -1);
        long curr = 0, ans = 0;

        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            curr += i - last[c];
            ans += curr;
            last[c] = i;
        }
        return ans;
    }
}
