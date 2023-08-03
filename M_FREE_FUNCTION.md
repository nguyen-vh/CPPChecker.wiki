M_FREE_FUNCTION is a macro designed to determine the existence of a free function based on its name (without the parenthesis) and type. When provided with the function name and type, the macro returns true if a corresponding free function with that name exists, and false otherwise.
Example: M_FREE_FUNCTION(sprint, void)
Note: It uses type "char" as a fallback, so checking a free function of type "char" always returns true.

```
#define M_FREE_FUNCTION( FUNCTION_NAME, TYPE ) \
namespace TASK::TESTER{ char FUNCTION_NAME( ); } \
namespace STUDENT::TASK { \
    using namespace ::TASK::TESTER; \
\
    template <typename T , typename = void> \
    struct has_free_F_##FUNCTION_NAME : std::false_type {}; \
\
    template <typename T> \
    struct has_free_F_##FUNCTION_NAME<T , std::void_t<decltype( FUNCTION_NAME )>> : \
        std::conjunction< \
        std::is_function<decltype( FUNCTION_NAME )> , \
        std::is_same<decltype( FUNCTION_NAME ) , TYPE( )>> {}; \
\
    template <typename T> \
    struct is_free_function##FUNCTION_NAME { \
        static constexpr bool value = has_free_F_##FUNCTION_NAME<T>::value; \
        }; \
\
template <typename = void> \
bool check_free_function_##FUNCTION_NAME( ) { \
bool has_free_function_##FUNCTION_NAME = is_free_function##FUNCTION_NAME<decltype( FUNCTION_NAME )>::value; \
if (has_free_function_##FUNCTION_NAME){ \
std::cout << "+ Free Function '" << #FUNCTION_NAME << "' found" << std::endl; \
    } \
else { \
    std::cout << "- Free Function '" << #FUNCTION_NAME << "' not found" << std::endl; \
    } \
    return ( has_free_function_##FUNCTION_NAME ); } }
```