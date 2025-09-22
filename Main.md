# Main
    public class Main {
        public static void main(String[] args) {
            MyTreeSet<Integer> treeSet = new MyTreeSet<>();
    
            treeSet.add(19);
            treeSet.add(228);
            treeSet.add(35);
    
            treeSet.printSet();
    
            treeSet.remove(228);
            System.out.println("_________________________");
    
            treeSet.printSet();
            System.out.println("_________________________");
    
            System.out.println(treeSet.contains(35));
            System.out.println(treeSet.contains(3826));
    
        }
    }
