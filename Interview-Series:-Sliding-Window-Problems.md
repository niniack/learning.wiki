Sources Used:
* [How to Solve Sliding Window Problems, Sergey Piterman](https://medium.com/outco/how-to-solve-sliding-window-problems-28d67601a66)

Sliding window problems have to do with the following [situations](https://medium.com/outco/how-to-solve-sliding-window-problems-28d67601a66): 
* iterable data structure (commonly a string)
* looking for a subrange within an array/string, such as longest, shortest, or a k value.
* the easiest solution is in O(N^2) or O(2^N) time complexity

Good to remember, that with O(N^2) or O(2^N) time complexities, "You’re throwing out a lot of good work, and you’re redoing a lot of useless work."

The sliding window problem is used to solve the problem in O(N) time and O(1) space complexity, essentially a single-pass solution.

Example Problem: Find the Longest Substring Without Repeating Characters


 