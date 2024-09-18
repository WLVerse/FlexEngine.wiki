# Static Class Manager

This pattern allows classes to manage their own objects.

The concept is simple, when the object is created, it stores itself in a static container inside its own class.

## Important Note

The scope of static members in a class is program scope.
When using the memory library, shared_ptr will remain in scope until the end of the program’s life.

Other static functions can be created to iterate through the container.

## Example

```cpp
// in ClassName.h

#include <vector>
#include <memory>

class ClassName
{
  // these must always be defined
  ClassName(); // ctor can be any kind of ctor
  ~ClassName();

  // note that this should always be a copy for safety
  // the only exception is if the list is very big
  static std::vector<std::shared_ptr<ClassName>> GetList() { return m_list; }

private:
  static std::vector<std::shared_ptr<ClassName>> m_list;
};
```

```cpp
// in ClassName.cpp
std::vector<std::shared_ptr<ClassName>> ClassName::m_list;

ClassName::ClassName()
{
  // all ctors must push back
  m_list.push_back(this);
}

ClassName::~ClassName()
{
  // dtor will automatically remove itself from the list
  m_list.erase(
    std::remove(m_list.begin(), m_list.end(), this),
    m_list.end()
  );
}
```

***

# Registry

Uses an `std::unordered_map` to store a unique list of data.

***

# Composition

Instead of inheriting, store the class itself as a member variable.

## Good
```cpp

class A
{
  int x;
};

class B
{
  A x;
  int y;
};

```

## Bad
```cpp

class A
{
  int x;
};

class B : A
{
  int y;
};

```

***

# Passthrough Specialization

Mainly for wrapper classes, passthrough gives the wrapper class the same kind of functionality as the actual class that it’s wrapping. For example, a `FileList` is a specialized `std::vector<Path>` so it contains passthrough functions like `push_back()` and `begin()` in addition to its own specialized functions like `each()` and `Browse()`.