# Argument parser
This page describes functions that interact with argument parser from `libddos2`. To use them in your module you need to do: `#include <ddos2/arguments.h>`<br>
## Functions
`void arguments_begin(hashtable* _arguments)`<br>
This function is used by `ddos2_begin`. It initialises argument system.<br>
<br>
`void argument_add_compulsory(char* name, char* description, argtype type)`<br>
Creates argument that must be set unless help argument is set.
* `name` – Name of argument. E.g. `--my-very-important-arg`
* `description` – short description of what your argument does.
* `type` – type of argument(`ARG_BOOL`,`ARG_INT`,`ARG_STR`).
<br>

`void argument_add(char* name, char* description, argtype type, argvalue _default, bool has_default_value, bool is_help)`
* `name` – Name of argument. E.g. `--my-very-important-arg`
* `description` – short description of what your argument does.
* `type` – type of argument(`ARG_BOOL`,`ARG_INT`,`ARG_STR`).
* `_default` – default value of an argument. If it there is no default value, use stub: `argbool(false)` or `argint(0)`
* `has_default_value` – set to true if your function has default value
* `is_help` – set to true if this argument should be hand