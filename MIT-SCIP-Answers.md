**Exercise 2.60.**  We specified that a set would be represented as a list with no duplicates. Now suppose we allow duplicates. For instance, the set {1,2,3} could be represented as the list (2 3 2 1 3 2 2). Design procedures `element-of-set?`, adjoin-set, union-set, and intersection-set that operate on this representation. How does the efficiency of each compare with the corresponding procedure for the non-duplicate representation? Are there applications for which you would use this representation in preference to the non-duplicate one?

**Answer**

The advantage of this implementation is simple: 

The `adjoin-set` method can add an element without having to check if the element exists. This makes `adjoin-set` an O(1) operation, not an O(N) operation for the non-duplicate implementation.

This has performance benefits for both `union-set` and `intersection-set`.

`union-set` performs at O(N) instead of O(N^2).

For e.g, for two sets: (1 1 2 4) (3 3 1 2)
``` scheme
(union-set (1 2 4) (1 3 3 1 2))
(union-set (2 4) (1 1 3 3 1 2))
(union-set (4) (2 1 1 3 3 1 2))
(union-set () (4 2 1 1 3 3 1 2))
(4 2 1 1 3 3 1 2)
```

`intersection-set` performs at O(N) instead of O(N^2):
``` scheme
(iter (1 1 2 4) (3 3 1 2) (iter (3 3 1 2) (1 1 2 4) ())
(iter (1 1 2 4) (3 3 1 2) (iter (3 1 2) (1 1 2 4) ())
(iter (1 1 2 4) (3 3 1 2) (iter (1 2) (1 1 2 4) ())
(iter (1 1 2 4) (3 3 1 2) (iter (2) (1 1 2 4) (1))
(iter (1 1 2 4) (3 3 1 2) (iter () (1 1 2 4) (2 1)
(iter (1 1 2 4) (3 3 1 2) (2 1))
(iter (1 2 4) (3 3 1 2) (1 2 1))
(iter (2 4) (3 3 1 2) (1 1 2 1))
(iter (4) (3 3 1 2) (2 1 1 2 1))
(iter () (3 3 1 2) (2 1 1 2 1))
(2 1 1 2 1)
```

This has obvious advantages for sets that contain many values. The performance benefits for small sets are negligible. The cost of this implementation is that the data is presented in such a way that it ceases to be a set. To obtain a true set -- for representation for a user -- duplicates would need to be removed, requiring a further O(N) operation.

**Exercise 2.61.** Give an implementation of `adjoin-set` using the ordered representation. By analogy with element-of-set? show how to take advantage of the ordering to produce a procedure that requires on the average about half as many steps as with the unordered representation.

**Answer.** For an ordered set `(2 3 6 9 12 15)` and we want to execute `adjoin-set` to add the number 7, we have to iterate through each element to determine where 7 must be placed. In this example, it will be placed between 6 and 9 to maintain the order of the set.

The following scenarios need to be considered:
* The element must be added to the end of the set, in which case each element in the set must be traversed.
* The element is already in the set, in which case the set it is returned.

``` scheme
(cons 2 (adjoin-set 7 '(3 6 9 12 15)))
(cons 2 (cons 3 (adjoin-set 7 '(6 9 12 15))))
(cons 2 (cons 3 (cons 6 (adjoin-set 7 '(9 12 15)))))
(cons 2 (cons 3 (cons 6 (cons 7 '(9 12 15)))))
(cons 2 (cons 3 (cons 6 '(7 9 12 15))))
;;...
'(2 3 6 7 9 12 15)
```

**Exercise 2.62.**  Give an O(n) implementation of union-set for sets represented as ordered lists.

**Answer**
The most important consideration is to provide an O(n) implementation so we must be careful. The easiest solution is for every element in set1, call `adjoin-set`. However, the `adjoin-set` solution is O(n), which means that for every element in set1, an O(n) operation will occur on set2. Therefore, this implementation would result in an O(n^2) solution.

The solution is actually very similar to `adjoin-set` for ordered sets. For example, the expanded syntax tree looks very similar to `adjoin-set` above. 

``` scheme
(union-set '(1 9 11 25 26) '(5 9 11 12 13 25 99))
(cons 1 (union-set '(9 11 25 26) '(5 9 11 12 13 25 99)))
(cons 1 (cons 5 (union-set '(9 11 25 26) '(9 11 12 13 25 99))))
(cons 1 (cons 5 (cons 9 (union-set '(11 25 26) '(11 12 13 25 99)))))
(cons 1 (cons 5 (cons 9 (cons 11 (union-set '(25 26) '(12 13 25 99))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (union-set '(25 26) '(13 25 99)))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 (union-set '(25 26) '(25 99))))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 (cons 25 (union-set '(26) '(99)))))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 (cons 25 (cons 26 (union-set '() '(99))))))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 (cons 25 (cons 26 '(99)))))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 (cons 25 '(26 99))))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 (cons 13 '(25 26 99)))))))
(cons 1 (cons 5 (cons 9 (cons 11 (cons 12 '(13 25 26 99))))))
;;...
'(1 5 9 11 12 13 25 26 99)
```
**Exercise 2.64.**  The following procedure list->tree converts an ordered list to a balanced binary tree. The helper procedure partial-tree takes as arguments an integer n and list of at least n elements and constructs a balanced tree containing the first n elements of the list. The result returned by partial-tree is a pair (formed with cons) whose car is the constructed tree and whose cdr is the list of elements not included in the tree.

a. Write a short paragraph explaining as clearly as you can how partial-tree works. Draw the tree produced by list->tree for the list (1 3 5 7 9 11).

**Answer.**
Given an ordered list, 'partial-tree' constructs a tree from the first n elements of the list. The possible return values are an empty list representing a leaf, or a list with the first element representing the tree with n elements,followed by the remaining elements of the original list. This is a recursive function; `partial-tree` is called to construct the trees for the left and right side branches of a node. The node value lies in the middle of the list of size n.
E.g:
```
`(partial-tree '(1 2 3 5 7 9 11 13 14 20 21 22 23 2) 7)`
| 1 2 3 | 5 | 7 9 11 | 13 14 20 21 22 23 29 |
|  LB   | N |   RB   |  Remaining elements  |
LB = Left Branch
N = Node
RB = Right Branch
```

The left branch will similarly be constructed using 'partial-tree':
```
(partial-tree '(1 2 3) 3)
|   1   |   2   |   3   |
|  LB   |   N   |  RB   |
```

Likewise for the right-branch.

To convert an entire list to a tree, 'partial-tree' is called within `list->tree` where n is the length of the list.

b. What is the order of growth in the number of steps required by `list->tree` to convert a list of n elements?

**Answer.**
Appending the terminating leaf node represented by an empty list: O(1)
`make-tree` is called for n elements in the list. Since `make-tree` builds a list of 3 elements, it's order of growth is O(1).

`partial-tree` recursively builds the left and right branches, where the number of elements of each are (n-1)/2 for each.

```
T(n)  = 2*T(n/2) + 0(1)
E.g:
T(14) = 2*T(7) + O(1)
T(7)  = 2*T(3) + O(1)
T(3)  = 2*T(1) + O(1)
T(1)  = O(1)
T(n)  = O(n)
```

This can be explained because for every element in the list, either representing a node or a leaf, an O(1) operation occurs.

**Exercise 2.70**
The following eight-symbol alphabet with associated relative frequencies was designed to efficiently encode the lyrics of 1950s rock songs. (Note that the ``symbols'' of an ``alphabet'' need not be individual letters.)

A	2	NA	16
BOOM	1	SHA	3
GET	2	YIP	9
JOB	2	WAH	1
Use generate-huffman-tree (exercise 2.69) to generate a corresponding Huffman tree, and use encode (exercise 2.68) to encode the following message:

Get a job

Sha na na na na na na na na

Get a job

Sha na na na na na na na na

Wah yip yip yip yip yip yip yip yip yip

Sha boom

How many bits are required for the encoding? What is the smallest number of bits that would be needed to encode this song if we used a fixed-length code for the eight-symbol alphabet?

**Answer**
First, we generate the tree, then we encode the message (song) and take the length of the result.

The length of the encoded message is 84. 

When using a fixed-length code, the size of an encoded symbol must be 3 (2 ^ 3 = 8). Hence, the size of the encoded message is 3 multiplied by the length of the song (36) which results in 108. 

**Exercise 2.71**
Suppose we have a Huffman tree for an alphabet of n symbols, and that the relative frequencies of the symbols are 1, 2, 4, ..., 2n-1. Sketch the tree for n=5; for n=10. In such a tree (for general n) how many bits are required to encode the most frequent symbol? the least frequent symbol?

**Answer**
After generating the trees for both n=5 and n=10, the number of bits required for the most frequent symbol is 1. For the least frequent symbol, it is n - 1. 

**Exercise 2.72**
Consider the encoding procedure that you designed in exercise 2.68. What is the order of growth in the number of steps needed to encode a symbol? Be sure to include the number of steps needed to search the symbol list at each node encountered. To answer this question in general is difficult. Consider the special case where the relative frequencies of the n symbols are as described in exercise 2.71, and give the order of growth (as a function of n) of the number of steps needed to encode the most frequent and least frequent symbols in the alphabet.

**Answer**
Inside 'encode-symbol', most of the operations, such as 'cons', 'leaf?', 'left-branch'/'right-branch' etc are O(1) operations. 'element-of-set?' is an O(N) operation. Each time the function traverses the tree, 'element-of-set?' is called. This needs to be taken into account as the branches of the tree are traversed. For the case where the tree is more or less balanced, the tree will be traversed as O(logN), so therefore, the order of growth is O(N*logN).

However, in the case where the trees are not balanced as shown in exercise 2.71, the order of growth can is O(N) for the most frequent symbol, and O(N^2) for the least frequent symbol.

Overall, the order of growth is O(N^2).
