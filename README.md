# 🎯 Основная идея
MyTreeSet реализован с использованием MyTreeMap, где:

Ключи в мапе - это элементы множества

Значения в мапе - фиктивная константа PRESENT

Множество использует структуру бинарного дерева из мапы

# 📁 Структура проекта
1. MyTreeMap<K, V> - Реализация бинарного дерева поиска

        java
        // Узел дерева хранит пару ключ-значение
        class Node {
            K key;      // Ключ для сравнения и поиска
            V value;    // Значение
            Node left;  // Левый потомок (меньшие ключи)
            Node right; // Правый потомок (большие ключи)
        }

Основные методы:

put() - добавление/обновление элемента

get() - поиск значения по ключу

remove() - удаление элемента

findNode() - поиск узла по ключу

2. MyTreeSet<E> - Множество на основе TreeMap

          java
          private final MyTreeMap<E, Object> map; // Делегирование всей логики мапе
          private static final Object PRESENT = new Object(); // Фиктивное значение

# 🔄 Как работает делегирование
Добавление элемента:

    java
    public boolean add(E element) {
        return this.map.put(element, PRESENT) == null;
    }

Если элемент уже есть → put() вернет старое значение (PRESENT) → false

Если элемента нет → put() вернет null → true

Проверка наличия:

    java
    public boolean contains(Object o) {
        return this.map.findNode(o) != null;
    }

Просто проверяем, существует ли узел с таким ключом в мапе

Удаление:

    java
    public boolean remove(Object o) {
        return this.map.remove(o) == null;
    }

Если элемента не было → remove() вернет null → false

Если элемент был → remove() вернет PRESENT → true

# 🌳 Структура данных
Бинарное дерево поиска (Binary Search Tree):

Для каждого узла:

Левые потомки < текущего узла

Правые потомки > текущего узла

Сложность операций: O(h), где h - высота дерева

В сбалансированном дереве: O(log n)

# 🚀 Пример выполнения кода

    java
    MyTreeSet<Integer> treeSet = new MyTreeSet<>();
    treeSet.add(19);
    treeSet.add(228);
    treeSet.add(35);

Структура дерева:

    text
        19
          \
          228
          /
        35
Вывод printSet():

    text
    19
    35
    228
