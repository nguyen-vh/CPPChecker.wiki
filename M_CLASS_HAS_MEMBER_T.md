The macro "M_CLASS_HAS_MEMBER_T" is designed to facilitate Substitution Failure Is Not An Error (SFINAE) techniques in C++ templates. By calling "M_CLASS_HAS_MEMBER_T(check_sprint, sprint, int)", the macro generates two templates that allow for conditional evaluation. The purpose of these templates is to determine whether a variable named "sprint" of type "int" exists inside a given class, regardless of its type.

To check for the existence of a member variable "sprint" within a class, one can use the macro like this: "M_CLASS_HAS_MEMBER_T(check_sprint, sprint, int)". Similarly, if you want to check for the existence of a member function named "sprint()" of type void, you can use the macro as follows: "M_CLASS_HAS_MEMBER_T(check_sprint_f, sprint(), void)".

If the "sprint" member variable or function is present within the class, as well as has the right type, the template call will return "true". On the other hand, if no such member exists, the template will return "false".

```
#define M_CLASS_HAS_MEMBER_T( NAME, MEMBER, TYPE ) \
template <typename T, typename = void> \
struct NAME : std::false_type {}; \
\
template <typename T> \
struct NAME<T , std::void_t<decltype( std::declval<T>( ).MEMBER )>> : std::is_same<decltype(std::declval<T>( ).MEMBER), TYPE>{};
```