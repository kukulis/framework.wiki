# Layered architecture framework apporach

Layers in this framework approach is a split of the classes/functions responsibility to a more general parts.

Layering principle may be adapted to any application, but we will analyze here web service "api" application or may be just web application in general.
Also we will try to have in mind good "traits" described in this page [Good framework traits](https://github.com/kukulis/framework/wiki)

## The layers of a web application

In the web application we will distinguish following layers:

* Starting point layer; or http request/response layer. (level 1)
* Business logic layer; (level 2)
* Data layer ( database, file system ); (level 3)
* Outside network resources layer ( email, other web services ); (level 3)
* Data representation layer ( views ); level (3)

We may now state, that if we want to keep high cohesion principle, then no class should take actions from more than one layer. Of course these layers should be able to interact each other, but then we will suggest this interaction implement only as a class/function call. Also these calls goes from top to bottom: that is any layer from a lower level ( level 3 ) should never call any function/class from a higher level (level 1,2).  Also class/function in a layer should never call a class/function from another layer if the level of the layer is the same ( Database layer should not call network class and so on ).

Each layer could be split in to following sublayers:

* services; 
* helpers; 
* data structures;

Data structures should be most independable to anything (if possible, because in database layer, annotations are used to relate class field to a column from database table. In a perfect layered architecture, this relation would be implemented using outside configuration files which is possible in ORM like "doctrine" (in php)  or "hibernate" (in java) ).

Helpers - the most tested classes. They know own layer data structures and lower layers data structures. Most helper should be put in the **business logic** layer. 

Services - the classes/functions - called from a higher layers functions/classes ( or from system in the level 1 ), and calls own helpers and lower layer services.
Programmer should always try to keep these classes function as small and as brief as possible.


## gains from a layered architecture.

The layering principle helps to keep a high cohesion and a low coupling principles in a very good manner. 
Also this architecture lets to run a "test covered" project.

Next we will provide practical situations and solutions following layered architecture principles.

