1. Assign each module a UID between 5 and 64<sup>1</sup> (henceforth denoted as *XX*).
1. Use text IDs between 1 and 999 for system-wide strings.
1. Use *XX*000 for the module name.
1. Use text IDs between *XX*001 and *XX*999 for module-specific strings (henceforth denoted as MSPs).
1. Replace ModuleInfo's moduleType field with the following struct:
    ```C
    struct
    {
        char type;
        char uid;
        int16_t reserved;
    }
    moduleTypeEx;
    ```
1. Store MSPs in A/CHDK/LANG/*XX*/*yyyyyyyy*.LNG.
1. Embed MSPs in the module at compilation time.
1. Load MSPs on demand.
1. Unload MSPs along with the module.

<sup>1</sup> UIDs 1-4 are reserved to module types as follows:
   1. Extensions
   2. Games
   3. Tools
   4. Scripting libraries