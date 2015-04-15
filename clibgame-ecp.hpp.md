### Documentation For `clibgame/ecp.hpp`

#### Component

`clibgame::Component::Component(clibgame::Entity*)`: This constructs a new component with its owner already set. Alternatively you can use the other constructor and the owner later.

`clibgame::Component::Component()`: This constructs a new component without its owner set.

`bool clibgame::Component::hasOwner() const`: Returns whether or not this Component's owner is set. It only compares the owner pointer against `nullptr`, so if there's an owner set that no longer exists it will falsely return true.

`clibgame::Entity& clibgame::Component::getOwner()`: Attempts to dereference the pointer into an Entity reference and returns said Entity reference.

`virtual std::string clibgame::Component::getName() const`: This should be implemented by any derived class. It should return a unique string that identifies this component relative to any other component.

`virtual void clibgame::Component::init(GLFWwindow*, const clibgame::ECP&, const clibgame::Res&)`: This function should be implemented by any derived class. It is run once upon registering this component inside of an entity.

`virtual void clibgame::Component::update(GLFWwindow* const clibgame::ECP&, float)`: This function is run every single update of the game. The provided `float` is the delta-step since the last update and this one. It is meant to be used to - as the name suggests - update a component.

`virtual void clibgame::Component::render() const`: This function is run every time the `ECP` is rendered. It is used to render a given component (if needed).

#### Entity

`clibgame::Entity::Entity(std::string, std::set<clibgame::Component*>)`: This constructor for an Entity creates an entity with an identifier string and a set of components to be registered.

`clibgame::Entity::Entity(std::string)`: This constructor creates for an Entity creates an entity without any of the at-creation components. It is instead intended to be used with `addComponent`.

`std::string clibgame::Entity::getUID() const`: This function accesses the (supposed-to-be) unique identifier of this entity. it is in the form of a `std::string`.

`void clibgame::Entity::addComponent(clibgame::Component*)`: This method adds a specific instance of a component to this Entity.

`void clibgame::Entity::removeComponent(clibgame::Component*)`: This method removes a specific instance of a component from this Entity.

`bool clibgame::Entity::hasComponent(std::string) const`: This function returns whether or not a component with a given identifier exists in this Entity.

`const clibgame::Component& clibgame::Entity::getComponent(std::string) const throw(std::runtime_error)`: This function attempts to find and dereference a component of a given name. If the component does not exist within this Entity, a `std::runtime_error` is thrown. If a component is found, a `const` reference is returned.

`clibgame::Component& clibgame::Entity::getComponent(std::string) throw(std::runtime_error)`: This method functions identically to the one above, only that it returns a non-`const` reference.

`void clibgame::Entity::initComponents(GLFWwindow*, const clibgame::ECP&, const clibgame::Res&)`: This method is automatically called at the appropriate time when using it within an ECP. It calls the `init` function on every component registered to this Entity.

`void clibgame::Entity::updateComponents(GLFWwindow*, const clibgame::ECP&, float)`: This method functions much like the above - only it calls the `update` function on the components of this Entity.

`void clibgame::Entity::renderComponents() const`: Again, much like both of the above functions this calls the `render` function on each of components in this Entity.

#### ECP

`clibgame::ECP::ECP()`: Creating a new, empty entity component system.

`void clibgame::ECP::addEntity(std::string, std::set<clibgame::Component*>)`: This method creates and adds a new entity with a given name and a set of components.

`void clibgame::ECP::addEntity(std::string)`: Much like the dichotomy between the two `Entity` constructors, this function adds a new Entity to the ECP without any initial components.

`bool clibgame::ECP::hasEntity(std::string) const`: This function returns whether or not this ECP contains an entity by the given name.

`const clibgame::Entity& getEntity(std::string) const throw(std::runtime_error)`: This function attempts to find and return a `const` reference to an entity. If no entity is found, it instead throws an `std::runtime_error`.

`clibgame::Entity& getEntity(std::string) throw(std::runtime_error)`: This method functions exactly as the above, only without the context of `const`.

`void clibgame::ECP::initEntities(GLFWwindow*, const clibgame::Res&)`, `void clibgame::ECP::updateEntities(GLFWwindow*, float)`, `void clibgame::ECP::renderEntities() const` all function like their cousins in `Entity` and `Component`. The difference between these and those lies only in the scope of the update. These set of functions call their corresponding methods on the `Entity`s contained in this `ECP`.