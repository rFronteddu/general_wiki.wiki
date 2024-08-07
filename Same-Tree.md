Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

```
class Solution {
    public boolean isSameTree (TreeNode p, TreeNode q) {
        if(p == null && q != null ||
           q == null && p != null) {
            return false;
        }
        if (p == null && q == null) {
            return true;
        }
        
        Queue<TreeNode> pq = new LinkedList<>();
        Queue<TreeNode> qq = new LinkedList<>();
        pq.add(p);
        qq.add(q);
        
        while (!pq.isEmpty() && !qq.isEmpty()) {
            if (pq.size() != qq.size()) {
                return false;
            }
           
            for (int i = 0; i < pq.size(); i++) {
                var a = pq.remove();
                var b = qq.remove();
                
                
                if (a.val != b.val) {
                    return false;
                }
                
                if (a.left == null && b.left != null || 
                    a.left != null && b.left == null) {
                    return false;
                }
                
                if (a.right == null && b.right != null || 
                    a.right != null && b.right == null) {
                    return false;
                }
                
                if (a.left != null) {
                    pq.add (a.left);
                }
                
                if (a.right != null) {
                    pq.add (a.right);
                }
                if (b.left != null) {
                    qq.add (b.left);
                }
                if (b.right != null) {
                    qq.add (b.right);
                }
            }
        }
        return pq.isEmpty() && qq.isEmpty();
    }
}
```