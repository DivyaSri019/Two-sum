# Two-sum
def twosum(nums, target):     index = {}     for i, num in enumerate(nums):         diff = target - num         if diff in index:             return [index[diff], i]         index[num] = i     return None   arr = list(map(int, input().split())) target = int(input()) result = twosum(arr, target) print(result)
