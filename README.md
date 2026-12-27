# Remove-one-element-to-make-the-array-strictly-increasing
class Solution:
    def canBeIncreasing(self, nums: list[int]) -> bool:
        n=len(nums)
        for  i in range(n):
            r=nums[:i]+nums[i+1:]
            if r==sorted(r) and len(set(r))==len(r):
                return True
        return False
