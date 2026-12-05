> # MemIO

It's currently **Windows 10 only** if you use anything else you have to update the Syscalls used in > the code.
You can find a table to update the Syscalls here: [Syscall Table](https://j00ru.vexillium.org/syscalls/nt/64/)

Since I'm going for stealth, none of the often monitored & hooked APIs are being used, insted its using the raw stub Syscall for each.

> *Also cuz of modern ACs mostly being kernel nowadays its not really usable against any of them*

**APIs Im avoiding**
- ``OpenProcess``
- ``CloseHandle``
- ``EnumProcessModules`` / ``EnumProcessModulesEx``
- ``GetModuleBaseName`` / ``GetModuleFileNameEx``
- ``CreateToolhelp32Snapshot``
- ``VirtualQueryEx``
- ``VirtualProtectEx``
- ``VirtualAllocEx``
- ``ReadProcessMemory`` 
- ``WriteProcessMemory``
- ``Process32First`` / ``Process32Next``

**Requirements**
- Windows 10 x64
- MSVC
- C++ Standard 20
- Administrator

### Guide
```cpp
#include "memory.hpp"

int main ( )
{
    if ( !memory::open_process( "notepad.exe" ) )
    {
        return{ 1 }; /* the process is dead */
    }

    /* base address of the opened process's main executable */
    uptr base = memory::get_base_address( );

    /* read a value */
    i32 value = memory::read<i32>( base + 0x1234 );

    /* write a value */
    memory::write<i32>( base + 0x1234, 42 );

    /* query info about an address */
    MEMORY_BASIC_INFORMATION mbi{ };
    bool success = memory::query( base + 0x1234, mbi );

    /* allocate memory */
    void* mem = memory::allocate( 0x10000, 4096, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE );

    /* change protection flags */
    DWORD old_prot;
    bool ok = memory::protect( uptr( mem ), 4096, PAGE_READONLY, &old_prot );

    /* read a std::string */
    std::string text = memory::read_string( base + 0x5678 );

    /* write a std::string */
    memory::write_string( base + 0x5678, "Hello, world!" );

    memory::close_process( );

    return{ 0 };
}
```
