Test

```C++
int main(int argc, char **argv)
{
  auto ProgramConfig = CreateProgramConfig().
                       CreateProgramConfig(defaults, CONFIG_SCHEMA).
                       CreateProgramConfig(fopen(file), CONFIG_SCHEMA).
                       CreateProgramConfig(argc, argv, CMDLINE_SCHEMA);
}
```
