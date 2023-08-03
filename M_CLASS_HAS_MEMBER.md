By calling M_CLASS_HAS_MEMBER( check_sprint, sprint ), the macro creates 2 templates for SFINAE and the template call will return true if a variable inside a class is called "sprint" (for functions call M_CLASS_HAS_MEMBER( check_sprint_f, sprint() )) otherwise returns false. This is regardless of type.

```
#define M_CLASS_HAS_MEMBER( NAME, MEMBER ) \
template <typename T, typename = void> \
struct NAME : std::false_type {}; \
\
template <typename T> \
struct NAME<T , std::void_t<decltype( std::declval<T>( ).MEMBER )>> : std::true_type {};
```