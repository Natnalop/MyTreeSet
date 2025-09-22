#MyTreeMap
    
    public class MyTreeMap<K, V> {
        class Node {
            public K key;
            public V value;
            public Node left;
            public Node right;
    
            Node(K key, V value) {
                this.key = key;
                this.value = value;
                left = null;
                right = null;
            }
        }
    
        private int size = 0;
        public Node root;
    
        public V put(K key, V value) {
            if (root == null) {
                root = new Node(key, value);
                size++;
                return null;
            }
            return putHelper(key, value, root);
        }
    
        private V putHelper(K key, V value, Node node) {
            Comparable<K> cKey = (Comparable<K>) key;
            int cmp = cKey.compareTo(node.key);
            if (cmp < 0) {
                if (node.left == null) {
                    node.left = new Node(key, value);
                    size++;
                    return null;
                }
                return putHelper(key, value, node.left);
            }
            if (cmp > 0) {
                if (node.right == null) {
                    node.right = new Node(key, value);
                    size++;
                    return null;
                }
                return putHelper(key, value, node.right);
            }
            if (cmp == 0) {
                V oldValue = node.value;
                node.value = value;
                return oldValue;
            }
            return null;
        }
    
        public V get(Object key) {
            Node node = findNode(key);
            if (node == null) {
                return null;
            }
            return node.value;
        }
    
        public Node findNode(Object key) {
            Comparable<K> cKey = (Comparable<K>) key;
            Node node = root;
            while (node != null) {
                int cmp = cKey.compareTo(node.key);
                if (cmp < 0) {
                    node = node.left;
                }
                if (cmp > 0) {
                    node = node.right;
                }
                if (cmp == 0) {
                    return node;
                }
            }
            return null;
        }
    
        private Node findParent(Object key) {
            Comparable<K> cKey = (Comparable<K>) key;
            Node child = root;
            Node parent = root;
            while (child != null) {
                int cmp = cKey.compareTo(child.key);
                if (cmp < 0) {
                    parent = child;
                    child = child.left;
                }
                if (cmp > 0) {
                    parent = child;
                    child = child.right;
                }
                if (cmp == 0) {
                    return parent;
                }
            }
            return null;
        }
    
        public V remove(Object key) {
            V oldValue = get(key);
            if (oldValue == null) {
                return null;
            }
            if (size == 1) {
                root = null;
                size--;
                return oldValue;
            }
            removeHelper(key);
            return oldValue;
        }
    
        private void removeHelper(Object key) {
            Node child = findNode(key);
            Node parent = findParent(key);
            if (child.left == null && child.right == null) {
                if (child == parent.left) parent.left = null;
                if (child == parent.right) parent.right = null;
                size--;
                return;
            }
            if (child.left == null) {
                if (child == parent.left) parent.left = child.right;
                if (child == parent.right) parent.right = child.right;
                if (child == parent) {
                    child.key = child.right.key;
                    child.value = child.right.value;
                    child.right = null;
                }
                size--;
                return;
            }
            if (child.right == null) {
                if (child == parent.left) parent.left = child.left;
                if (child == parent.right) parent.right = child.left;
                if (child == parent) {
                    child.key = child.left.key;
                    child.value = child.left.value;
                    child.left = null;
                }
                size--;
                return;
            }
            Node receiver = findSmallest(child.right);
            removeHelper(receiver.key);
            child.key = receiver.key;
            child.value = receiver.value;
        }
    
        private Node findSmallest(Node node) {
            if (node.left == null) {
                return node;
            }
            return findSmallest(node.left);
        }
    
        public void printTree() {
            if (this.root == null) {
                System.out.println("Tree is empty");
                return;
            }
            System.out.println("Root = " + this.root.value);
            this.LER(this.root);
        }
    
        private void LER(Node node) {
            if (node.left != null) {
                this.LER(node.left);
            }
            System.out.println(node.value);
            if (node.right != null) {
                this.LER(node.right);
            }
        }
    }
