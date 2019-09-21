**Problem:** You are given an array and you need to find number of tripets of indices `(i,j,k)`  such that the elements at those indices are in geometric progression for a given common ratio `r` and `i<j<k`.

[[READ] Look here for sample inputs and more explanation](https://www.hackerrank.com/challenges/count-triplets-1/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=dictionaries-hashmaps).

Take a minute to look at the problem before reading on. Make a list of observations, even if they are trivial. You do not want to make any assumptions because it could a different approach which may operate only under that assumption. 

**Observations**
* The array is not sorted, so you could be provided `<1, 3, 9, 81, 9, 27>`
* The array will not necessarily contain values in the geometric progression. So, the input `<1, 3, 9, 81, 9, 27, 81, 15>` is valid
* A triplet does not need to be consecutive. It can be a distance away.
* If you have multiple values, they are seen to be unique. In the example above, the triplet (1,3,9) is not the same as (1,3,9) because there are two 9s.

**Visual/Verbal Algorithm**

Let's take a simple input `<1,3,9,9,27,81>`. The answer we should receive is 6: (1,3,9), (1,3,9), (3,9,27), (3,9,27), (9,27,81), (9,27,81).

We want to avoid passing over the vector multiple times. We should try to obtain all the information we need within one pass. "Obtaining" information means it needs to be retrievable for our algorithm. Obtaining can be done with arrays. But, obtaining quickly is done with maps or sets, because it has an O(1) lookup time. So, we're going for an O(N) complexity solution. 




