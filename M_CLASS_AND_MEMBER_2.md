M_CLASS_AND_MEMBER_2 is a macro that combines the class, where its members are being checked, with the names provided from either M_CLASS_HAS_MEMBER or M_CLASS_HAS_MEMBER_T. It also includes strings representing the names of the members, which are used for generating output messages. Let's take an example to illustrate its usage: M_CLASS_AND_MEMBER_2(AnExampleClass, check_sprint_f_t, "void sprint()", check_sprint_t, "int sprint").

When calling this template, it will only return true if both members exist within the class and, for type checking, only if they have the correct types, too.

```
#define M_CLASS_AND_MEMBER_2( CLASSNAME, NAME_FROM_HAS_MEMBER, MEMBER_STRING, NAME_FROM_HAS_MEMBER_2, MEMBER_STRING_2 ) \
namespace TASK::TESTER { using CLASSNAME = No; } \
\
template <typename T> \
bool CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER( ) { \
    bool result = NAME_FROM_HAS_MEMBER<T>::value; \
    if (result) { \
        std::cout << "+  > Member '" << MEMBER_STRING << "' found" << std::endl; \
    } else { \
        std::cout << "-  > Member '" << MEMBER_STRING << "' not found" << std::endl; \
    } \
    return result; \
} \
\
template <typename T> \
bool CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER_2( ) { \
    bool result = NAME_FROM_HAS_MEMBER_2<T>::value; \
    if (result) { \
        std::cout << "+  > Member '" << MEMBER_STRING_2 << "' found\n" << std::endl; \
    } else { \
        std::cout << "-  > Member '" << MEMBER_STRING_2 << "' not found\n" << std::endl; \
    } \
    return result; \
} \
\
template <typename T> \
bool check_##CLASSNAME() { \
    bool classResult = check_class<T>( ); \
    bool resultMember = CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER<T>( ); \
    bool resultMember_2 = CLASSNAME##_class_has_Member_##NAME_FROM_HAS_MEMBER_2<T>( ); \
    return ( classResult && resultMember && resultMember_2 ); \
}
```



