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
* The element must be added to the end of the set, in which each element in the set must be traversed.
* The element is already in the set, in which case the set it is returned.

``` scheme
(cons 2 (adjoin-set 7 '(3 6 9 12 15)))
(cons 2 (cons 3 (adjoin-set 7 '(6 9 12 15))))
(cons 2 (cons 3 (cons 6 (adjoin-set 7 '(9 12 15)))))
(cons 2 (cons 3 (cons 6 (cons 7 '(9 12 15)))))
(cons 2 (cons 3 (cons 6 '(7 9 12 15))))
'(2 3 6 7 9 12 15)
```


