M_FALLBACKS Macro which adds fallbacks for the calls in M_MAIN. It is highly advisable to have M_FALLBACKS as first call.

```
#define M_FALLBACKS \
struct Filler {}; \
template <typename T , typename = void> \
struct check_Filler : std::true_type {}; \
template <typename = void> \
    bool check_free_function_Filler( ){ return true; } \
template <typename = void> \
    bool check_free_variable_Filler( ){ return true; } \
namespace TASK::TESTER { struct No {}; } 
```