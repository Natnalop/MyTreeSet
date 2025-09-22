# MyTreeSet
    public class MyTreeSet<E> {
        private static final Object PRESENT = new Object();
    
        private final MyTreeMap<E, Object> map;
    
        public MyTreeSet() {
            this.map = new MyTreeMap<>();
        }
    
        public boolean add(E element) {
            return this.map.put(element, PRESENT) == null;
        }
    
        public boolean remove(Object o) {
            return this.map.remove(o) == null;
        }
    
        public boolean contains(Object o) {
            return this.map.findNode(o) != null;
        }
    
        private void LER(MyTreeMap.Node node) {
            if (node.left != null) {
                this.LER(node.left);
            }
            System.out.println(node.key);
            if (node.right != null) {
                this.LER(node.right);
            }
        }
    
        public void printSet() {
            if (this.map.root == null) {
                System.out.println("Set is empty");
                return;
            }
            this.LER(this.map.root);
        }
    }
