## AAATree Exploitation Directions:

### There are two data structures we want to complete:
1. Auxiliary Tree: A treap which maintain the information of the virtual sons.

2. Link-Cut Tree: A global splay which maintain the information of the chains.

### Every LCT node has a member of Auxiliary Tree object.
The Auxiliary Tree must support these operations:

1. Add an son: add(LCTNode *p);

2. Delete an son: delete(LCTNode *p);

3. Maintain the information when structure changed.