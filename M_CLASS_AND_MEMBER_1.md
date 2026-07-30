M_CLASS_AND_MEMBER_1 is a macro that combines the class where its members are being checked with the name provided from either M_CLASS_HAS_MEMBER or M_CLASS_HAS_MEMBER_T, along with a string representing the name of the member, which is used for generating an output message. Let's take an example to illustrate its usage: M_CLASS_AND_MEMBER_1(AnExampleClass, check_sprint_f_t, "sprint()").

When calling this template, it will only return true if the member exist within the class and, for type checking, only if it had the correct type.

```cpp
#define M_CLASS_AND_MEMBER_1( CLASSNAME, NAME_FROM_HAS_MEMBER, MEMBER_STRING ) \
namespace TASK::TESTER{ using CLASSNAME = No; } \
template <typename T> \
bool CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER( ) { \
    bool result = NAME_FROM_HAS_MEMBER<T>::value; \
    if (result) { \
        std::cout << "+  > Member '" << MEMBER_STRING << "' found\n" << std::endl; \
    } else { \
        std::cout << "-  > Member '" << MEMBER_STRING << "' not found\n" << std::endl; \
    } \
    return result; } \
\
template <typename T> \
bool check_##CLASSNAME( ) { \
    bool classResult = check_class<T>( ); \
    bool resultMember = CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER<T>( ); \
    return ( classResult && resultMember ); \
    } 
```