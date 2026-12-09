I need to learn how to build a class diagram for an api in typescript can have interfaces, abstract classes, classes that extends a superclass, or classes that implements a interface ou another class. Also, use the diagram to see the atributes, access mode (public, protected and so on). inheritance, methods, dtos and so on. For instance, in my company api we have a interface Repository<T> global. Then each module for instance for collection of products in mongodb we have a another another interface or class (i do not remember) that extends or inherites that global interface. Then a class repository for that collection that extends or inherites the repository for the module and has the implmentation. So would be something like this:

interface Repository<T>{
...
}

interface or class (has only methods declaration) ProductRepository extends Repository<Product>{
...
}

class ProductRepositoryImplementation extends ProductRepository{
....
}

So how could this be present in the class diagram?

Write a mermaid document that will be imported into draw.io.
