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
* Helpers layer (level 99)

We may now state, that if we want to keep high cohesion principle, then no class should take actions from more than one layer. Of course these layers should be able to interact each other, but then we will suggest this interaction implement only as a class/function call. Also these calls goes from top to bottom: that is any layer from a lower level ( level 3 ) should never call any function/class from a higher level (level 1,2). 

