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

