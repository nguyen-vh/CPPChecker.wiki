M_CLASS_AND_MEMBER_1 combines the class in which the members are being checked with the name given from either M_CLASS_HAS_MEMBER or M_CLASS_HAS MEMBER_T and a string with the name of the member for the output message. Example: M_CLASS_AND_MEMBER_1( AnExampleClass, check_sprint_f_t, "sprint()")

```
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