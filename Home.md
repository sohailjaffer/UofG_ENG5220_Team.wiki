Welcome to the UofG_ENG5220_Team wiki!
# Auto Revert X
## Introduction

Auto Revert X is a  project designed to revolutionize remote-controlled car navigation. Built around a Raspberry Pi 3B housed on a custom PCB, this project integrates advanced features like IR sensors and software control to offer unparalleled functionality.

Auto Revert X enables precise and effortless control over the movement of a remote-controlled car. With a simple click of a button in the software interface, users can command the car to move forward, backward, left, or right. But what sets Auto Revert X apart is its unique ability to automatically retrace its path in reverse upon activation of the reverse function.

This innovative capability serves several crucial purposes:

1. **Efficiency:** By autonomously navigating back along its previous route, Auto Revert X streamlines navigation tasks, saving valuable time and effort, especially in complex environments.
2. **Safety:** Equipped with IR sensors, Auto Revert X enhances safety by detecting obstacles in its path and adjusting its trajectory to avoid collisions. This feature ensures smooth and accident-free operation, even in crowded or cluttered spaces.
3. **Convenience:** The convenience of remote control via software cannot be overstated. Users can effortlessly maneuver the car from a distance, eliminating the need for manual intervention and allowing for seamless operation in various scenarios.

It also has practical benefits, Auto Revert X also caters to users who may struggle with the task of reversing a vehicle manually. By automating this process, the project simplifies car navigation for individuals of all skill levels, making it accessible and user-friendly.

Auto Revert X represents a leap forward in remote-controlled car technology, offering unparalleled ease of control, enhanced safety features, and efficient navigation capabilities. Whether for recreational use or practical applications, this project promises to redefine the way we interact with remote-controlled vehicles.

##Software 
We use the above software to apply in our projects, because for these projects, we use Android studio as our UI interface, and use Visual Studio Code and Cmake for C++ coding to complete the driver of our self-propelled vehicle and upload it to GitHub.

## Requirements

### **Component**

We need the following hardware to complete this project, Raspberry Pi board ($50), Self-propelled vehicle (£11), Buck Converter (£6.99), Battery Pack (£12), IR Sensor (£5.79),PCB board (£15), Ultrasound sensors (£7.49), the overall project cost is approximately  £108. And install the required drivers and compilation software.

### Cost

Rasberry Pi 3 - **£ 50**

Self-propelled vehicle -  **£ 11**

Ulrtrasound sensor HC-SR0 - **£ 7.49**

**Ni-Mh Rechargeable Battery Pack - £ 12**

Buck Converter **LM2596S-ADJ 3A DC-DC - £ 6.99**

**IR Infrared Obstacle Avoidance Sensor  - £ 5.79**

PCB borad - **£ 15**

## Code

For more information please refer to the following link : https://github.com/sohailjaffer/UofG_ENG5220_Team

**DataLogger**

#include "DataLogger.h"

DataLogger::DataLogger() {
    //starttime = std::chrono::milliseconds(0);
}

void DataLogger::setStartTime(const std::chrono::milliseconds& time) {
    starttime = time;
}
 
void DataLogger::WriteUserData(LogEntry& entry) {


    std::ofstream userInputLog("UserDataLog.txt", std::ios_base::app);
    if (!userInputLog.is_open()) {
        std::cerr << "Error opening user data file" << std::endl;
        return;
    }
    std::chrono::milliseconds time_diff = (entry.timestamp - starttime);
    userInputLog << "Timestamp: " << time_diff.count() << ", Buffer data: " << entry.buffer << std::endl;
    userInputLog.close();
}

std::vector<std::string> DataLogger::ReadUserData() {

    std::ifstream userInputLog("UserDataLog.txt");
    std::vector<std::string> lines;

    if (!userInputLog.is_open()) {
        std::cerr << "Error opening user data file" << std::endl;
        return lines;
    }

    std::string line;
    while (std::getline(userInputLog, line)) {
        lines.push_back(line);
    }

    userInputLog.close();
    return lines;
}

void DataLogger::deleteFile(const std::string& filename) {

    if (std::remove(filename.c_str()) != 0) {
        std::cerr << "Error deleting file: " << filename << std::endl;
    }
    else {
        std::cout << "File deleted successfully: " << filename << std::endl;
    }
}

bool DataLogger::fileExists(const std::string& filename) {
    std::ifstream file(filename);
    return file.good(); // Returns true if the file exists and is accessible
}

### IR sensor
#include "IR_sensor.h"
#include "MotorController.h"
#include <iostream>
#include <cstring>
#include <cstdlib>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>

IR_sensor::IR_sensor(int gpio) : IRsensorGPIO(gpio) {


#ifdef USE_GPIOd

struct gpiod_chip *chip = gpiod_chip_open("/dev/gpiochip0");
    if (!chip) {
        perror("GPIOchip0 failed\n");
        return;
    }

    struct gpiod_line *lineIR = gpiod_chip_get_line(chip, IRsensorGPIO);
    if (!lineIR) {
        perror("Get line for IR sensor failed\n");
        gpiod_chip_close(chip);
        return;
    }

    gpiod_line_request_input(lineIR, "IR-sensor");

    gpiod_line_request_both_edges_events(lineIR, "IR-sensor-events");

    gpiod_line_release(lineIR);
    gpiod_chip_close(chip);


#else
    // Initialize pigpio library
    if (gpioInitialise() < 0) {
        std::cout << "Sensor gpio init failed!!" << std::endl;
        return;
    }

    gpioSetMode(IRsensorGPIO, PI_INPUT);
    gpioSetPullUpDown(IRsensorGPIO, PI_PUD_UP); // Set pull-up resistor

    gpioSetISRFuncEx(IRsensorGPIO, EITHER_EDGE, 0, sensorCallback, this); // Debounce set to 0ms 

#endif
}

IR_sensor::~IR_sensor() {
#ifndef USE_GPIOd
    gpioTerminate();
#endif
}

// function to set the callback function of the IR sensor

void IR_sensor::setCallbackFunction(std::function<void(int)> callback) {
    callbackFunction = callback;
}
// GPIO ISR callback function 
void IR_sensor::sensorCallback(int gpio, int level, uint32_t tick, void* userData) {
    IR_sensor* sensor = static_cast<IR_sensor*>(userData);

    // Call the callback function with sensor GPIO
    if (sensor->callbackFunction) {
        sensor->callbackFunction(sensor->IRsensorGPIO);
    }
}

int IR_sensor::getIRsensorGPIO() const {
    return IRsensorGPIO;
}

### MotorController

#include "main.h"
#include "MotorController.h"
#include "DataLogger.h"
#include "autoRevert.h"
#include <gpiod.h>


int MotorController::gpioInit()
{

#ifdef USE_GPIOd

     return 0;



#else
        if (gpioInitialise() < 0)
        {
            std::cerr << "PIGPIO Initialization failed." << std::endl;
            return 1;
        }
        return 0;

#endif




}

void MotorController::test(int LED_PIN)
{

#ifndef USE_GPIOd
    gpioInit();

    gpioSetMode(LED_PIN, PI_OUTPUT);

    for (int i = 0; i < 10; ++i)
    {

        gpioWrite(LED_PIN, 1);
        sleep(1);
        gpioWrite(LED_PIN, 0);
        sleep(1);
    }

    gpioTerminate();
#endif
}

void MotorController::testHbridge(void)
{

#ifndef USE_GPIOd
    if (gpioInitialise() < 0)
    {
        // Initialization failed
        return;
    }

    gpioSetMode(input1, PI_OUTPUT);
    gpioSetMode(input2, PI_OUTPUT);
    gpioSetMode(speedA, PI_OUTPUT);
    gpioSetMode(speedB, PI_OUTPUT);

    gpioWrite(input1, 1); // Set input1 to HIGH
    gpioWrite(input2, 0); // Set input2 to LOW
    gpioPWM(speedA, 255); // Set speedA to a value between 0 and 255

    gpioWrite(input3, 1); // Set input1 to HIGH
    gpioWrite(input4, 0); // Set input2 to LOW
    gpioPWM(speedB, 255); // Set speedA to a value between 0 and 255

    sleep(1);

    gpioWrite(input1, 0); // Set input1 to HIGH
    gpioWrite(input2, 1); // Set input2 to LOW
    gpioPWM(speedA, 255); // Set speedA to a value between 0 and 255

    gpioWrite(input3, 0); // Set input1 to HIGH
    gpioWrite(input4, 1); // Set input2 to LOW
    gpioPWM(speedB, 255); // Set speedA to a value between 0 and 255

    sleep(1);

    gpioWrite(input1, 0); // Turn off input1
    gpioWrite(input2, 0); // Turn off input2
    gpioPWM(speedA, 0);   // Turn off the motor

    gpioWrite(input3, 0); // Turn off input1
    gpioWrite(input4, 0); // Turn off input2
    gpioPWM(speedB, 0);   // Turn off the motor

    gpioTerminate();

#endif
}
void MotorController::resetMotors()
{
#ifndef USE_GPIOd


    gpioWrite(input1, 0); // Turn off input1
    gpioWrite(input2, 0); // Turn off input2
    gpioPWM(speedA, 0);   // Turn off the motor

    gpioWrite(input3, 0); // Turn off input1
    gpioWrite(input4, 0); // Turn off input2
    gpioPWM(speedB, 0);   // Turn off the motor

    // gpioTerminate();
#endif
}

void MotorController::beep(int time)
{
#ifndef USE_GPIOd

    gpioSetMode(buzzer, PI_OUTPUT);
    gpioWrite(buzzer, 1); // Turn off input1
    sleep(time);
    gpioWrite(buzzer, 0); // Turn off input1
#endif
}

void MotorController::terminateGPIO()
{
#ifndef USE_GPIOd

    gpioTerminate();
#endif
}

void MotorController::setMotorDirection(int input1Pin, int input2Pin, int speedPin, int direction, int speed)
{
#ifdef USE_GPIOd

    struct gpiod_chip *chip = gpiod_chip_open("/dev/gpiochip1");
    if (!chip)
    {
        perror("GPIOchip0 failed\n");
        return;
    }

    struct gpiod_line *line1 = gpiod_chip_get_line(chip, input1Pin);
    struct gpiod_line *line2 = gpiod_chip_get_line(chip, input2Pin);
    struct gpiod_line *lineSpeed = gpiod_chip_get_line(chip, speedPin);

    gpiod_line_request_output(line1, "H-bridge1", 0);
    gpiod_line_request_output(line2, "H-bridge2", 0);
    gpiod_line_request_output(lineSpeed, "H-bridge-speed", 0);

    gpiod_line_set_value(line1, direction);
    gpiod_line_set_value(line2, !direction); // Invert direction

    for (int i = 0; i < 10; ++i)
    {
        gpiod_line_set_value(lineSpeed, speed);
        usleep(speed * 1000); 
        gpiod_line_set_value(lineSpeed, !speed);
        usleep((100 - speed) * 1000); 
    }
// reset the pins 
    gpiod_line_release(line1);
    gpiod_line_release(line2);
    gpiod_line_release(lineSpeed);
    gpiod_chip_close(chip);
#else
// --- PIGPIO CODE  -------------
    gpioSetMode(input1Pin, PI_OUTPUT);
    gpioSetMode(input2Pin, PI_OUTPUT);
    gpioSetMode(speedPin, PI_OUTPUT);

    gpioWrite(input1Pin, direction);
    gpioWrite(input2Pin, !direction); // Invert direction
    gpioPWM(speedPin, speed);
#endif
}




void MotorController::stopMotor(int speedPin)
{
#ifndef USE_GPIOd

    gpioPWM(speedPin, 0); // Turn off the motor
#endif 
}

/**
 * @brief This activates the H bridge which has 4 inputs. 
 * input 1 and 2 are for Main motor 
 * input 3 and 4 for steering motor. 
 *                    H Bridge Control Table 
 * ----------------------------------------------------------
 *            Input1  Input2  Input3 Input4  Speed A   SpeedB
 *   forward    1       0      0        0       1         0
 *   Backwards  0       1      0        0       1         0
 *   Right      0       0      1        0       0         1
 *   Left       0       0      0        1       0         1
 *   FWR        1       0      1        0       1         1  
 *   FWL        1       0      0        1       1         1  
 *   BWR        0       1      1        0       1         1  
 *   BWL        0       1      0        1       1         1  
 * ----------------------------------------------------------
 * @param speed - The Duty cycle of the Motor for Motor Speed.
*/ 
void MotorController::forward(int speed)
{
    setMotorDirection(input1, input2, speedA, 1, speed); 
    beep(0.1);

    usleep(100000); // Sleep for 1 second (in microseconds)
    stopMotor(speedA);
}

void MotorController::backward(int speed)
{
    setMotorDirection(input1, input2, speedA, 0, speed);
    usleep(100000);
    stopMotor(speedA);
}

void MotorController::left(int speed)
{
    setMotorDirection(input3, input4, speedB, 0, speed);

    usleep(100000);
    stopMotor(speedB);
}

void MotorController::right(int speed)
{
    setMotorDirection(input3, input4, speedB, 1, speed);
    usleep(100000);
    stopMotor(speedB);
    // testHbridge();
}

void MotorController::forwardRight(int speed)
{

    setMotorDirection(input1, input2, speedA, 1, speed);
    setMotorDirection(input3, input4, speedB, 1, speed);
    usleep(100000);
    stopMotor(speedB);
    stopMotor(speedA);
}

void MotorController::forwardLeft(int speed)
{
    setMotorDirection(input1, input2, speedA, 1, speed);
    setMotorDirection(input3, input4, speedB, 0, speed);
    usleep(100000);
    stopMotor(speedB);
    stopMotor(speedA);
}

void MotorController::backwardRight(int speed)
{
    setMotorDirection(input1, input2, speedA, 0, speed);
    setMotorDirection(input3, input4, speedB, 1, speed);
    usleep(100000);
    stopMotor(speedB);
    stopMotor(speedA);
}
void MotorController::backwardLeft(int speed)
{

    setMotorDirection(input1, input2, speedA, 0, speed);
    setMotorDirection(input3, input4, speedB, 0, speed);
    usleep(100000);
    stopMotor(speedB);
    stopMotor(speedA);
}
bool record = false;

/**
 * @brief This functions acts as a stub, which handles the request from the user and
 * runs particular functions. Then the data along with timestamp is logged into a textfile to be used later.
 * 
 * @param buffer Contains the raw Data recieved by User via network sockets. 
 * "$1": Moves the motor backward at full speed if the 'frontFlag' is not set.
 * "$2": Moves the motor forward at full speed if the 'backFlag' is not set.
 * "$3": Rotates the motor to the left at full speed.
 * "$4": Rotates the motor to the right at full speed.
 * "$5": Moves the motor diagonally backward-right at full speed if the 'frontFlag' is not set.
 * "$6": Moves the motor diagonally backward-left at full speed if the 'frontFlag' is not set.
 * "$7": Moves the motor diagonally forward-right at full speed if the 'backFlag' is not set.
 * "$8": Moves the motor diagonally forward-left at full speed if the 'backFlag' is not set.
 * "$9": Deletes the "UserDataLog.txt" file and starts recording user commands for logging.
 * "$10": Checks if the "UserDataLog.txt" file exists, and if found, starts the AutoRevert process.
 * 
 * 
 * 
*/

void MotorController::motorHandler(char *buffer)
{

    DataLogger datalogger;
    AutoRevert autorevert;

   
    if (strcmp(buffer, "$1") == 0)
    {
        gpioInit();
        if (!frontFlag)
            backward(255);
    }
    else if (strcmp(buffer, "$2") == 0)
    {
        gpioInit();
        if (!backFlag)

            forward(255);

        // sleep(0.1);
        // wait(100);
    }
    else if (strcmp(buffer, "$3") == 0)
    {
        gpioInit();
        left(255);

        // sleep(0.1);
        // wait(100);
    }
    else if (strcmp(buffer, "$4") == 0)
    {
        gpioInit();
        right(255);
    }
    else if (strcmp(buffer, "$5") == 0)
    {

        gpioInit();
        if (!frontFlag)
            backwardRight(255);
    }
    else if (strcmp(buffer, "$6") == 0)
    {

        gpioInit();
        if (!frontFlag)
            backwardLeft(255);
    }
    else if (strcmp(buffer, "$7") == 0)
    {

        gpioInit();
        if (!backFlag)
            forwardRight(255);
    }
    else if (strcmp(buffer, "$8") == 0)
    {

        gpioInit();
        if (!backFlag)
            forwardLeft(255);
    }

    else if (strcmp(buffer, "$9") == 0)
    {
        datalogger.deleteFile("UserDataLog.txt");
        datalogger.starttime = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::high_resolution_clock::now().time_since_epoch());
        record = true;
    }
    else if (strcmp(buffer, "$10") == 0)
    {

        //  pthread_join(thread2, NULL);
        bool filefound = datalogger.fileExists("UserDataLog.txt");
        if (filefound)
        {
            std::cout << "Starting AutoRevert " << std::endl;
            pthread_create(&Revthread, NULL, autorevert.reverseThread, NULL);
            pthread_join(Revthread, NULL);

            //autorevert.startReversing();

            record = false;
        }
        else
        {
            std::cout << "Cannot Reverse No Saved Data Available " << std::endl;
        }
    }

    else
    {
        // Unknown command
        std::cout << "Unknown command: " << buffer << std::endl;
    }

    if (record && strcmp(buffer, "$10") != 0)
    {
        LogEntry userLog;
        std::strcpy(userLog.buffer, buffer);
        userLog.timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::high_resolution_clock::now().time_since_epoch());

        datalogger.WriteUserData(userLog);
    }

    memset(buffer, 0, sizeof(buffer));
}

// this functions performs the opposite functions to that of MotorCallback


/**
 * @brief This function 
 * 
 * @param buffer Contains the raw Data recieved by User via network sockets. 
 * "$1": Moves the motor forward at full speed if the 'frontFlag' is not set.
 * "$2": Moves the motor backward at full speed if the 'backFlag' is not set.
 * "$3": Rotates the motor to the right at full speed.
 * "$4": Rotates the motor to the left at full speed.
 * "$5": Moves the motor diagonally forward-right at full speed if the 'frontFlag' is not set.
 * "$6": Moves the motor diagonally forward-left at full speed if the 'frontFlag' is not set.
 * "$7": Moves the motor diagonally backward-right at full speed if the 'backFlag' is not set.
 * "$8": Moves the motor diagonally backward-left at full speed if the 'backFlag' is not set.
 * "$9": Deletes the "UserDataLog.txt" file and starts recording user commands for logging.
 * "$10": Checks if the "UserDataLog.txt" file exists, and if found, starts the AutoRevert process.
 * 
 * 
 * 
*/

void MotorController::reverseAssistHandler(char *buffer)
{

    DataLogger datalogger;

    if (strcmp(buffer, "$1") == 0)
    {
        gpioInit();
        if (!backFlag)

            forward(255);
    }
    else if (strcmp(buffer, "$2") == 0)
    {
        gpioInit();
        if (!frontFlag)

            backward(255);

        // sleep(0.1);
        // wait(100);
    }
    else if (strcmp(buffer, "$3") == 0)
    {
        gpioInit();
        left(255);

        // sleep(0.1);
        // wait(100);
    }
    else if (strcmp(buffer, "$4") == 0)
    {
        gpioInit();
        right(255);

    }
    else if (strcmp(buffer, "$5") == 0)
    {

        gpioInit();
        if (!backFlag)

            forwardRight(255);
    }
    else if (strcmp(buffer, "$6") == 0)
    {

        gpioInit();
        if (!backFlag)

            forwardLeft(255);
    }
    else if (strcmp(buffer, "$7") == 0)
    {

        gpioInit();
        if (!frontFlag)

            backwardRight(255);
    }
    else if (strcmp(buffer, "$8") == 0)
    {

        gpioInit();
        if (!frontFlag)

            backwardLeft(255);
    }

    else
    {
        // Unknown command
        std::cout << "Unknown command: " << buffer << std::endl;
    }
}



##Function
We use IR senors placed on the edge of the car, which can effectively measure distances in Forward and Backward directions, and use the collected feedback information to judge through Phyton programs which will giving the signal to the Raspberry Pi to mapulate the vehicles , and we give it the ability to detect obstacles. Judge and control the distance to obstacles. When we turn on the recording function, we can use the "Auto Vehicle Reverse Assist" to record data along the way to simulate reverse operations to reduce vehicle damage caused by human losses.

##During the process
Prerequisites: We encountered many problems along the way, such as how to place parts, maintenance of cloth parts, program testing and software settings. Here we completed the use of Raspberry Pi to process C++ signal instructions to complete our Through a series of commands, we use the Visual Studio Code software to integrate all the program codes and compile them into debug checks using the Phyton language; in this action, we wrote a Wifi multi-execution Thread encoding allows us to use multiple IPs to upload our instructions simultaneously. When we transmit the command to Wifi and then to the Raspberry Pi, we use this to process various complex actions and program judgments, and by continuously returning data, the car can judge and automatically correct the servo motor to complete the Reverse action process. 


## **Social Media**

During this period we operated social software to explain the production process of our project.

https://www.instagram.com/autorevertx/

https://github.com/sohailjaffer/UofG_ENG5220_Team

https://www.youtube.com/@AutoRevertX/featured


## Conclusion

### In Auto Vehicle Reverse Assist system, each of us had a meeting from the initial topic decision, to the group report, to even the product assembly circuit design, social platform management, to the final self-propelled vehicle assembly and programming. We learned the skills of mutual cooperation and group communication based on our respective skills, and everyone participated in embedded language (C++) programming, such as Phyton language, C++ language and Java web design. Regarding coding, we spent a lot of time learning new theoretical knowledge to improve our projects. Although we did not achieve the ideal results, we still achieved certain results.