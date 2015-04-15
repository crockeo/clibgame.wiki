### Documentation For `clibgame/ecp.hpp`

#### Component

`clibgame::Component::Component(clibgame::Entity*)`: This constructs a new component with its owner already set. Alternatively you can use the other constructor and the owner later.

`clibgame::Component::Component()`: This constructs a new component without its owner set.

`bool clibgame::Component::hasOwner() const`: Returns whether or not this Component's owner is set. It only compares the owner pointer against `nullptr`, so if there's an owner set that no longer exists it will falsely return true.

`clibgame::Entity& clibgame::Component::getOwner()`: Attempts to dereference the pointer into an Entity reference and returns said Entity reference.

`virtual std::string clibgame::Component::getName() const`: This should be implemented by any derived class. It should return a unique string that identifies this component relative to any other component.

`virtual void clibgame::Component::init(GLFWwindow*, const ECP&, const Res&)`: This function should be implemented by any derived class. It is run once upon registering this component inside of an entity.

`virtual void clibgame::Component::update(GLFWwindow* const ECP&, float)`: This function is run every single update of the game. The provided `float` is the delta-step since the last update and this one. It is meant to be used to - as the name suggests - update a component.

`virtual void clibgame::Component::render() const`: This function is run every time the `ECP` is rendered. It is used to render a given component (if needed).

#### Entity

`clibgame::Entity::Entity(std::string, std::set<clibgame::Component*>)`: This constructor for an Entity creates an entity with an identifier string and a set of components to be registered.

`clibgame::Entity::Entity(std::string)`: This constructor creates for an Entity creates an entity without any of the at-creation components. It is instead intended to be used with `addComponent`.

`std::string clibgame::Entity::getUID() const`: This function accesses the (supposed-to-be) unique identifier of this entity. it is in the form of a `std::string`.

`void clibgame::Entity::addComponent(clibgame::Component*)`: This method adds a specific instance of a component to this Entity.

`void clibgame::Entity::removeComponent(clibgame::Component*)`: This method removes a specific instance of a component from this Entity.

`bool clibgame::Entity::hasComponent(std::string) const`: This function returns whether or not a component with a given identifier exists in this Entity.

**TODO**: This stuff below a little later.

        // Getting a const ref to a component from this entity.
        const Component& getComponent(std::string) const throw(std::runtime_error);

        // Getting a ref to a component from the entity.
        Component& getComponent(std::string) throw(std::runtime_error);

        // Initializing the set of components in this Entity.
        void initComponents(GLFWwindow*, const ECP&, const Res&);

        // Updating the set of components.
        void updateComponents(GLFWwindow*, const ECP&, float);

        // Rendering the set of components.
        void renderComponents() const;
    };

#### ECP

    class ECP {
    private:
        std::map<std::string, Entity> entities;

    public:
        // Creating an empty ECP.
        ECP();

        // Adding a new entity with a set of components.
        void addEntity(std::string, std::set<Component*>);

        // Adding a new entity.
        void addEntity(std::string);

        // Checking if this ECP contains an entity by a given name.
        bool hasEntity(std::string) const;

        // Getting a const reference to an entity.
        const Entity& getEntity(std::string) const throw(std::runtime_error);

        // Getting a reference to an entity.
        Entity& getEntity(std::string) throw(std::runtime_error);

        // Initializing the set of entities.
        void initEntities(GLFWwindow*, const Res&);

        // Updating the set of entities.
        void updateEntities(GLFWwindow*, float);

        // Rendering the set of entities.
        void renderEntities() const;