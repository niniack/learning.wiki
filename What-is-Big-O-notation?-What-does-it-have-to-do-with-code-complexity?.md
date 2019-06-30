**Sources Used:**
* [Mastering Data Structures & Algorithms using C and C++, Udemy](https://www.udemy.com/datastructurescncpp/)
* [Big-O notation explained by a self-taught programmer, Justin Abrahms](https://justin.abrah.ms/computer-science/big-o-notation-explained.html)

**Time Complexity**:

The number of elements it takes to carry out an operation. 
* Assume there are 10 integers in an array. In order to determine whether the integer 3 exists, you would have to look through all of the elements at most. Hence, the time complexity or the order O is O(10). 
* Generalizing this, we can say that with an array of n elements, the worst time complexity (assuming every element must be looked at before returning the needed value) is O(n). 
* When looking for an element, given the index, it is a direct retrieval from a known memory location. Hence, the time complexity there is always O(1). 

Let's look at a simple piece of code: 

```cpp
int main(){
  for (int i=0; i<array.size(); i++){
    if(array[i] == 10)
      return true;
  }
  return false;
}
```

We can say that there are a "n" number of elements in the array. The complexity of this function is then O(n): in the worst case, the for-loop must iterate over every element within the array before returning `false`. 

Let's look at another example:
```cpp 
void Book :: getPrice() {
  cout << "Title: " << book.info['0'] << endl; 
  cout << "Price: $"<< book.info['1'] << endl; 
  cout << endl;
}
```

It's a bit of an unnecessarily complex example, with a bit of Object-Oriented thrown in, but the idea is simple. In this case, the software stores the title of the book at index 0 and the price at index 1 of the "info" array. The time complexity here is O(1), or constant, because the program simply retrieves the value from the specified memory location, without having the look at any other indices and what is stored there.

Another example: 
```cpp
int main() {
  string s1 = "Hello";
  size_t len = s1.size();
  int sum = 0;
  for (size_t i=0; i<len; i++){
    char check = s1[i];
    for (size_t j=0; j<len; j++){
      if (check == s1[j])
        sum += 1;
      if (sum > 1){
        cout << "This sentence is not unique, it atleast repeats:" << check << endl;
        return 0;
      }
    }
    sum = 0;
  }
}
```

This piece of code looks for whether there is a duplicate character in a string. This specific implementation, not the most efficient, has a complexity of O(n^2), because it has two for-loops, each of them iterating through the n number of elements in the s1 variable. 

But, what if the second for-loop was iterating only through an m number of elements? Then, the complexity is simply O(n*m). 

Take a look at a comparison between complexities: 

![Source: [Adrian Mejia](https://adrianmejia.com/most-popular-algorithms-time-complexity-every-programmer-should-know-free-online-tutorial-course/)](https://adrianmejia.com/images/big-o-running-time-complexity.png "Big-O Complexity Comparsion")
Source: [Adrian Mejia](https://adrianmejia.com/most-popular-algorithms-time-complexity-every-programmer-should-know-free-online-tutorial-course/)

**Woah, how do you get that O(log n)?**

A binary search actually has an O(log n) time complexity.

Let's say you have an array of 10 elements, and you're specifically looking for the location of 23. You could parse through it in a linear way, sure (what's the complexity there?). Or, you could use a binary search.

1 | 5 | 6 | 10 | 12 | 16 | 17 | 19 | 21 | 23 

The basic ideas is that you take a middle pivot. So, we take 12 or 16, doesn't matter. Say, 12. We then check if our wanted value is greater than or less than this pivot and discard the unneeded half. 23 > 12, so we discard the left half to get: 

12 | 16 | 17 | 19 | 21 | 23 

Pick another pivot. 19. 23 > 19. Discard left half.

19 | 21 | 23 

Pick 21. Discard left half.
 
21 | 23

Discard 21. Voila!

Instead of looking through 10 elements, you only divided the array 3 times. 

For a mathematical look as to why it is specifically O(log n) look at [this article](https://hackernoon.com/what-does-the-time-complexity-o-log-n-actually-mean-45f94bb5bfbf) 















