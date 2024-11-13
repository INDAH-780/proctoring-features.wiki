
# Getting started

***

## Features Overview
> The Proctoring Library is a comprehensive suite of tools designed to ensure the integrity and security of online exams. It provides various proctoring features that can be easily integrated into any web-based exam platform. This includes functionality such as fullscreen enforcement, activity monitoring, time tracking, and suspicious activity detection.

### Fullscreen Enforcement
> Ensures the exam is taken in fullscreen mode, preventing users from switching tabs or minimizing the browser.

> **How it works:** 
> The library forces the browser into fullscreen mode on page load and blocks users from exiting fullscreen during the exam.

> **Usage:**

> ````javascript
>  ProctoringLibrary.enforceFullscreen();
> ````

###  Window Switching Detection
> Detects if the user switches tabs, minimizes the browser window, or opens a new window during the exam. This behavior is flagged as suspicious.

> **How it works:**
>  The library listens for focus changes on the browser and triggers alerts if a tab switch is detected.

> **Usage:**
> ````javascript
>  ProctoringLibrary.detectWindowSwitching();
> ````
###  Keystroke Logging
> Tracks keystrokes during the exam to monitor suspicious behavior, such as using keyboard shortcuts for cheating.

> **How it works:** 
> Logs every keypress event.

> **Usage:**
> ````javascript
> ProctoringLibrary.initLogging((key) => {
>   console.log(`Key pressed: ${key}`);
> });
> ````
### Timer Notifications
> Displays periodic notifications about the total duration time and remaining time during the exam, based on the total exam time set by the user’s application.

> **How it works:**
> Alerts are sent every 15 minutes, showing the total time spent and the time left in the exam. The remaining time is calculated according to the total exam time set in the user’s application, ensuring it aligns with the exam's duration.

> **Usage:**
> ````javascript
> ProctoringLibrary.startTimerNotification();
> ````

> **Key Details of the startNotification function:**
> - ExamDuration: The total duration of the exam in minutes, as defined by the application you intend using the library.
> - updateInterval: The interval in minutes after which the timer notification will update, typically set to 15 minutes.

> **The notification will show:**

> Exam time: "This exam will be written in [examDuration] minutes".

> Elapse and Remaining time: "You have been writing for [elapsed time]." and "[time left] minutes remaining."

 ### Periodic Screenshot Capture
> Takes screenshots of the user's screen and webcam at regular intervals[15 minutes interval] to ensure they are not using unauthorized tools during the exam.

> **How it works:**
> Screenshots are captured periodically based on the configuration set in the library.

> **Usage:**
> ````javascript
> ProctoringLibrary.startScreenshotCapture();
> ````

 ### Session Summary and Reporting
> Generates a session report that includes details such as time spent, screenshots taken, and any suspicious activities detected.

> **How it works:** 
> At the end of the exam, the library generates a summary of the session for audit purposes.

> **Usage:**
> ````javascript
> return () => {
>       clearInterval(intervalRef.current);
>       ProctoringLibrary.endSession();
>     };
> ````

***

## Integration
### 1. Install the Library
> To begin using the Proctoring Library, you need to install it in your project. The library is available via npm.

> ````javascript
> npm install proctoring-features
> ````
### 2. Initialize Proctoring Features
> Once installed, you can initialize and configure the proctoring features in your page. 
> Import the library and configure the proctoring tools to start monitoring the user’s activity.

>  **a. Importing the library in your project**
> ````javascript
> import ProctoringLibrary from 'proctoring-features';
> ````
> **b. Using it in your project**

> Refer to [[Features Overview|internal-ref]] for usage

## Customization Options
> - **Fullscreen Mode:** 
> You can customize the fullscreen behavior by deciding whether the fullscreen mode should be enforced immediately or based on user interaction.

> - **Timer Notifications:** 
> Adjust the frequency of notifications, or change the time interval to suit your exam structure.

> - **Suspicious Activity Detection:**
>  You can modify the criteria for suspicious activity or add custom detection rules.


***

##  Example Use Case: Online Exam

***

## Use Cases
> - **Online Exams:** Ensure that students do not cheat by switching tabs or using unauthorized tools during an exam.
> - **Certifications:** Monitor participants to ensure the integrity of online certification processes.
> - **Secure Surveys:** Use the library in secure online survey applications that require user focus and activity tracking.


***

## Changelog
 ### a. Version 1.0.0
       - Initial release.
       - Features:
         * Fullscreen enforcement.
         * Keystroke logging.
         * Window switching detection.
         * Suspicious activity detection.
         * Session summary and reporting.
         * Periodic screenshot capture (screen only).
### b. Version 1.1.0
       - Features added
         * Added customizability for timer notification intervals.
         * Added an option to adjust the suspicious activity detection threshold.
         * Improved fullscreen enforcement, ensuring it works across more browsers.
         * Added the ability to capture both screen and webcam simultaneously in screenshots.


***

## Contributing
> We welcome contributions to the Proctoring Library. If you would like to contribute, please follow these steps:

> - Fork the repository.
> - Clone your fork to your local machine.
> - Create a new branch for your feature or bugfix.
> - Make your changes and test them.
> - Submit a pull request with a detailed description of your changes.

***

## License
> The Proctoring Library is licensed under the MIT License.

***

## Contact
> For support or to report issues, please contact us via [mbahindah780@gmail.com].

