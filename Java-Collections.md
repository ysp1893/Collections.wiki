Welcome to the Collections wiki!

SRC: [javatPoint](https://www.javatpoint.com/collections-in-java)

# Java Collections

## Introduction
The Collection in Java is a framework that provides an architecture to store and manipulate the group of objects.Any group of individual objects which are represented as a single unit is known as the collection of the objects.

Java Collections can achieve all the operations that you perform on a data such as searching, sorting, insertion, manipulation, and deletion.
Java Collection means a single unit of objects. The Java Collection framework provides many interfaces (Set, List, Queue, Deque) and classes (ArrayList, Vector, LinkedList, PriorityQueue, HashSet, LinkedHashSet, TreeSet).

In Java, a separate framework named the “Collection Framework” has been defined in JDK 1.2 which holds all the collection classes and interface in it. The Collection interface (java.util.Collection) and Map interface (java.util.Map) are the two main “root” interfaces of Java collection classes.

## What is a Framework?
A framework is a set of classes and interfaces which provide a ready-made architecture. In order to implement a new feature or a class, there is no need to define a framework. However, an optimal object-oriented design always includes a framework with a collection of classes such that all the classes perform the same kind of task.

## Advantages of the Collection Framework:
1. ### Consistent API: 
The API has a basic set of interfaces like Collection, Set, List, or Map, all the classes (ArrayList, LinkedList, Vector, etc) that implement these interfaces have some common set of methods.

2. ### Reduces programming effort: 
A programmer doesn’t have to worry about the design of the Collection but rather he can focus on its best use in his program. Therefore, the basic concept of Object-oriented programming (i.e.) abstraction has been successfully implemented.

3. ### Increases program speed and quality:
Increases performance by providing high-performance implementations of useful data structures and algorithms because in this case, the programmer need not think of the best implementation of a specific data structure. He can simply use the best implementation to drastically boost the performance of his algorithm/program.

4. ### It provides ready-made architecture.

5. ### It represents a set of classes and interfaces

## Hierarchy of the Collection Framework: 
![Java Collection Hierarchy](https://user-images.githubusercontent.com/46160770/103769391-2a280580-504a-11eb-8b1f-6a413c77eb4a.png)
The **java.util** package contains all the classes and interfaces for the Collection framework.

## Methods of the Collection Framework: 

| Method Name | Description |
| ------------------------- | -------------------------------------- |
| public boolean add(E e) | It is used to insert an element in this collection. |
| public boolean addAll(Collection<? extends E> c) | It is used to insert the specified collection elements in the invoking collection. |
| public boolean remove(Object element) | It is used to delete an element from the collection. |
| public boolean removeAll(Collection<?> c) | It is used to delete all the elements of the specified collection from the invoking collection.
| default boolean removeIf(Predicate<? super E> filter) | It is used to insert the specified collection elements in the invoking collection.
| public boolean retainAll(Collection<?> c) | It is used to delete all the elements of invoking collection except the specified collection.
| public int size() | It returns the total number of elements in the collection.
| public void clear() | It removes the total number of elements from the collection.
| public boolean contains(Object element) | It is used to search for an element.
| public boolean containsAll(Collection<?> c) | It is used to search the specified collection in the collection.
| public Iterator iterator() | It returns an iterator.
| public Object[] toArray() | It converts collection into array.
| public <T> T[]	toArray(T[] a) | It converts collection into array. Here, the runtime type of the returned array is that of the specified array. |
| public boolean isEmpty() | It checks if collection is empty.
| default Stream<E> parallelStream() | It returns a possibly parallel Stream with the collection as its source.
| default Stream<E> stream() | It returns a sequential Stream with the collection as its source.
| default Spliterator<E> spliterator() | It generates a Spliterator over the specified elements in the collection.
| public boolean equals(Object element) | It matches two collections.
| public int hashCode() | It returns the hash code number of the collection.

We will see the programs.