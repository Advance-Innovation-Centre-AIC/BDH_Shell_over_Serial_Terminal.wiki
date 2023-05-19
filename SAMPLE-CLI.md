# Sample CLI

## Add New Application

1. **Create New Application**  
   <img src="https://github.com/Advance-Innovation-Centre-AIC/BDH_Shell_over_Serial_Terminal/assets/88732241/057cde5d-6fea-4107-9d75-34c81700925a.png" width="300">

2. **Select Board**  
   <img src="https://github.com/Advance-Innovation-Centre-AIC/BDH_Shell_over_Serial_Terminal/assets/88732241/9c722166-a0a6-4415-b2e7-ab3a048849a5.png" width="800">

3. **Select Project**  
   <img src="https://github.com/Advance-Innovation-Centre-AIC/BDH_Shell_over_Serial_Terminal/assets/88732241/096830f7-91a3-47ad-b498-3bb349ef4078.png" width="800">

## Coding explained:
1. **Coding**  
![image](https://github.com/Advance-Innovation-Centre-AIC/BDH_Shell_over_Serial_Terminal/assets/88732241/9d4a1683-c273-447e-9d92-085ef960be0c)
> usrcmd.c
The CLI (Command Line Interface) provides a way for users to interact with the system through text-based commands. Here is the detail of each function.
* `cmd_table_t`: This is a struct that includes a command name, a description, and a function that is executed when the command is entered.

* `cmdlist[]`: This is a list of the custom commands available in the shell. Each command corresponds to a specific function that is executed when the command is entered.

* `usrcmd_execute()`: This function executes a given command by looking it up in the cmdlist and calling its corresponding function.

* `usrcmd_ntopt_callback()`: This is the callback function for the command parsing library. It is invoked when a command is entered, and it executes the appropriate function based on the entered command.

* `Command Functions`: Functions like usrcmd_help(), usrcmd_info(), usrcmd_clear(), etc. are the implementations of the custom commands. They are executed when the corresponding command is entered into the shell.

* `usrcmd_task()`: This function is where the command line interface starts. It initializes the shell, sets the prompt, and then starts executing commands.





