#define BUFFERSIZE 50
Defines the input buffer size in number of incoming commands

#define DEFAULT_FEEDRATE 100
If no Feed rate has been specified this is the initial value assumed for the 'F' variable

#define MAX_VAL 2147483630
The value assigned to a g-code parameter, when no value is provided, indicating null

#define LASER_IS_SYNRAD
Prevents a laser connected to the PWM to fire before properly initiated by sending a trickle current to it during warmup and keeping the gas ionized when initialized but not firing.

#define X_MAX_POS_MM 250
#define Y_MAX_POS_MM 250
The maximum coordinates allowed. If the laser is sent to G0X{X_MAX_POS_MM}Y{Y_MAX_POS_MM} the data value sent to the Galvo will be 65535(max accepted by protocol)

#define LASER_MIN_PWM_PERCENT 10

#define LASER_MAX 255
#define LASER_RESOLUTION 12;
The PWM value mapping. Pin output is:
 map(COMMANDED_VALUE,0,LASER_MAX, (LASER_MIN_PWM_PERCENT/100)*2^LASER_RESOLUTION, 2^LASER_RESOLUTION)