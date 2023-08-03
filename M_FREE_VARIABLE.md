M_FREE_VARIABLEN is a macro designed to determine the existence of a free variable based on its name and type. When provided with the function name and type, the macro returns true if a corresponding free variable with that name exists, and false otherwise. Example: M_FREE_VARIABLE(sprint, double)
Note: It uses a type "char" for fallbacks, so checking a free variable of type "char" always returns true.

```
#define M_FREE_VARIABLE( VARIABLE_NAME, TYPE ) \
namespace TASK::TESTER{ char VARIABLE_NAME{}; } \
namespace STUDENT::TASK { \
    using namespace ::TASK::TESTER; \
\
    template <typename T , typename = void> \
    struct has_free_V_##VARIABLE_NAME : std::false_type {}; \
\
    template <typename T> \
    struct has_free_V_##VARIABLE_NAME<T , std::void_t<decltype( VARIABLE_NAME )>> : \
        std::conjunction< \
        std::is_object<decltype( VARIABLE_NAME )> , \
        std::is_same<decltype( VARIABLE_NAME ) , TYPE>> {}; \
\
    template <typename T> \
    struct is_free_variable##VARIABLE_NAME { \
        static constexpr bool value = has_free_V_##VARIABLE_NAME<T>::value; \
        }; \
\
template <typename = void> \
bool check_free_variable_##VARIABLE_NAME( ) { \
bool has_free_variable_##VARIABLE_NAME = is_free_variable##VARIABLE_NAME<decltype( VARIABLE_NAME )>::value; \
if (has_free_variable_##VARIABLE_NAME){ \
std::cout << "+ Free Variable '" << #VARIABLE_NAME << "' found" << std::endl; \
    } \
else { \
    std::cout << "- Free Variable '" << #VARIABLE_NAME << "' not found" << std::endl; \
    } \
    return ( has_free_variable_##VARIABLE_NAME ); } }
```