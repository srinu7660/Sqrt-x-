# Sqrt-x-
class Solution:     def mySqrt(self,x):         if x&lt;2:return x         l,r,res=1,x//2,0         while l&lt;=r:             m=(l+r)//2             if m*m==x:return m             if m*m&lt;x:res=m;l=m+1             else:r=m-1         return res
