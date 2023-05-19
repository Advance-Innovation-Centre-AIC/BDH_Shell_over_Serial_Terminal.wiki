Welcome to the BDH_Shell_over_Serial_Terminalminal- wiki!
# Create Temperature CLI
- First, you need to add a function prototype for the new command:
``` 
static int usrcmd_temperature(int argc, char **argv); 
```

- Next, add the new command to the cmd_table_t list:
```

static const cmd_table_t cmdlist[] = {
    ...
    { "temp", " Read the temperature sensor's value", usrcmd_temperature },
    ...
};
``` 
- Now, you need to define the usrcmd_temperature function. For this example, I'll use a dummy function that returns a random temperature value. You should replace the content of this function with the actual code to read the temperature sensor you're using.
```

#include <stdlib.h> // Include this header for using the rand() function

static int usrcmd_temperature(int argc, char **argv)
{
    // Replace the following lines with the actual code to read the temperature sensor
    int temperature = rand() % 100; // Generate a random temperature value between 0 and 99
    printf("Temperature: %d°C\n", temperature);

    return 0;
}
```



