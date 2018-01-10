```java
package kr.co.test;

import java.awt.ItemSelectable;
import java.util.*;

public class AlgoMain {
    
    public static Cluster getCluster(List<Cluster> CClist, String a) {
        
        for (Cluster x : CClist) {
            List<String> s = x.items;
            
            if (s.contains(a)) {
                return x;
            }
        }
        return null;
    }
    
    public static void MergeCluster(List<Cluster> CClist, Cluster a, Cluster b) {
                
        CClist.add(new Cluster(a, b));
                
        CClist.remove(a);
        CClist.remove(b);        
    }

    public static void main(String[] args) {
        
        EdgeList [] edge = new EdgeList[10];
        edge[0] = new EdgeList("ab", "a", "b", 1);
        edge[1] = new EdgeList("bc", "b", "c", 1);
        edge[2] = new EdgeList("ad", "a", "d", 2);
        edge[3] = new EdgeList("ac", "a", "c", 3);
        edge[4] = new EdgeList("ae", "a", "e", 3);
        edge[5] = new EdgeList("bd", "b", "d", 4);
        edge[6] = new EdgeList("de", "d", "e", 4);
        edge[7] = new EdgeList("cd", "c", "d", 5);
        edge[8] = new EdgeList("ce", "c", "e", 5);
        edge[9] = new EdgeList("be", "b", "e", 6);
                
        List<EdgeList> T = new ArrayList<EdgeList>();
        List<EdgeList> H = new ArrayList<EdgeList>();
        List<EdgeList> F = new ArrayList<EdgeList>();
        List<EdgeList> F_remove = new ArrayList<EdgeList>();
        
        List<Cluster> CClist = new ArrayList<Cluster>();

        CClist.add(new Cluster("a"));
        CClist.add(new Cluster("b"));
        CClist.add(new Cluster("c"));
        CClist.add(new Cluster("d"));
        CClist.add(new Cluster("e"));
        
        //show
//        List<EdgeList> Show_F = new ArrayList<EdgeList>();
//        
//        for (int i = 0; i < 10; i++) {
//            Show_F.add(edge[i]);            
//        }
                                
        for (int i = 0; i < edge.length; i++) {
            F.add(edge[i]);            
        }
                        
        for (EdgeList edgeid : F) {
                        
            if (CClist.size() == 1) {
                break;
            }
            
            H = new ArrayList<EdgeList>();    
                    
            if (!F_remove.contains(edgeid)) {                
                
                for (EdgeList edgeid2 : F) {
                    
                    if (edgeid.getWeight() == edgeid2.getWeight()) {                        
                        F_remove.add(edgeid2);
                        
                        if (getCluster(CClist, edgeid2.getNode1()) != getCluster(CClist, edgeid2.getNode2())) {                                                                                    
                            T.add(edgeid2);
                            H.add(edgeid2);                            
                        }                            
                    } 
                }
                
                for (EdgeList edgeid2 : H) {
                    
                    MergeCluster(CClist, getCluster(CClist, edgeid2.getNode1()), getCluster(CClist, edgeid2.getNode2()));
                }
                    
            }
            
//            Show_F.remove(F_remove);
//            System.out.print("Show_F : ");
//            for (int i = 0; i < Show_F.size(); i++) {
//                System.out.print(Show_F.get(i).getEdgeid() + " ");
//            }
//            System.out.println();                        
            
            System.out.print("F_removed : ");
            for (int i = 0; i < F_remove.size(); i++) {
                System.out.print(F.get(i).getEdgeid() + " ");
            }
            System.out.println();
                        
            System.out.print("T : ");
            for (int i = 0; i < T.size(); i++) {
                System.out.print(T.get(i).getEdgeid() + " ");
            }
            System.out.println();
            
            System.out.print("H : ");
            for (int i = 0; i < H.size(); i++) {
                System.out.print(H.get(i).getEdgeid() + " ");
            }
            System.out.println();
            
            System.out.print("Cluster : ");
            for (int i = 0; i < CClist.size(); i++) {
                System.out.print(CClist.get(i).items + " ");
            }
            System.out.println();
            
            System.out.println("-------------------------");            

        }    
    }
}

class EdgeList {
     private String edgeid;
     private String node1;
     private String node2;
     private int weight;
     
     EdgeList(String edgeid, String node1, String node2, int weight) {
         this.edgeid = edgeid;
         this.node1 = node1;
         this.node2 = node2;
         this.weight = weight;
     }
     
     public String getEdgeid() {
            return edgeid;
        }
     public void setEdgeid(String edgeid) {
         this.edgeid = edgeid;
     }
     public String getNode1() {
            return node1;
        }
     public void setNode1(String node1) {
         this.node1 = node1;
     }
     public String getNode2() {
            return node2;
        }
     public void setNode2(String node2) {
         this.node2 = node2;
     }
     public int getWeight() {
            return weight;
        }
     public void setWeight(int weight) {
         this.weight = weight;
     }
}

class Cluster { 
    public List<String> items = new ArrayList<String>();
    
    Cluster(String item) {
        this.items.add(item);
    }
    
    Cluster(String item1, String item2) {
        this.items.add(item1);
        this.items.add(item2);
    }
    
    Cluster(Cluster item1, Cluster item2) {
        for (String a : item1.items) {
            this.items.add(a);
        }
        for (String a : item2.items) {
            this.items.add(a);
        }
    }    
}
```






