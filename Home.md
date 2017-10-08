Design a dictionary data structure in which search, insertion and deletion can all be processsed in O(1) time in the worst case.You may assume the set elements ad integers drawn from a finite set 1,2,3,...n and initialization can take O(n) time.

The answer is Hashmap : Hashmap is the data structure where insert, search and delete can be implemented in constant time.
Three operations are defined as 👍 
1. insert(x) : it checks if x is already present in hash map and insert accordingly.

2.search(x) : it searches for x in hash map

3.delete(x) : It deletes element x in hash map

Implementation in Java

import java.util.HashMap;
import java.util.Arrays;

public class HashMapDS {
    HashMap<Integer,Integer> hash;
    public static int key =1;

    public HashMapDS() {
             hash = new HashMap<Integer, Integer>();
             
    }
    public static void main(String args[]) {
       HashMapDS ds = new HashMapDS();
       ds.insert(1);
       ds.insert(2);
       ds.insert(3);
       ds.insert(4);
       ds.insert(5);
    //   for (int i =0;i<ds.
    //   System.out.println("ds"+ds);
    
    System.out.println("search is"+ds.search(45));
    ds.delete(4);
    
    System.out.println(ds.search(4));
    
    }
    public void insert(int x){
        //int key = 1;
         if (hash.get(x) != null)
          return;
           hash.put(key,x);
           System.out.println("key"+key);
           key = key+1;
    }
    public void delete(int x){
         if (hash.get(x) == null)
          return;
           hash.remove(x);
        
    }
    public Integer search(int x){
        System.out.println("x"+x);
        return hash.get(x);
    }
}

