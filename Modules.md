Modules allow to ddos2 to run on different platform as well as perform different type of DoS attacks. Each module must have 3 functions which will be run while main program is being initialised. To work with program libddos2 should be used(you could find headers in `library/include/libddos2`). Modules are loaded dynamically from shared objects(`.so`) which after successful build are put into `bin/modules/`
# Functions 
The following functions should be implemented in each module(of course, they could be just stubs):
* `module_config_t* mod_on_load(program_config_t* config)` – runned after module was loaded. Here you should register arguments and return information about your module(see below for detailed explanations)
* `void mod_on_init(void)` – Runned after arguments being parsed and some other stuff is done
* `void mod_on_run(void)` – Runned when program is initialised and ready to run **only in case if name of your module was passed after `--module` argument**

