
# Getting started

***

## Feature Overview
The Proctoring Library is a comprehensive suite of tools designed to ensure the integrity and security of online exams. It provides various proctoring features that can be easily integrated into any web-based exam platform. This includes functionality such as fullscreen enforcement, activity monitoring, time tracking, and suspicious activity detection.

### Fullscreen Enforcement
Ensures the exam is taken in fullscreen mode, preventing users from switching tabs or minimizing the browser.

** How it works:** 
The library forces the browser into fullscreen mode on page load and blocks users from exiting fullscreen during the exam.

**Usage:**

````javascript
 ProctoringLibrary.enforceFullscreen();

````

###  Window Switching Detection
Detects if the user switches tabs, minimizes the browser window, or opens a new window during the exam. This behavior is flagged as suspicious.

**How it works:**
 The library listens for focus changes on the browser and triggers alerts if a tab switch is detected.

**Usage:**
````javascript
 ProctoringLibrary.detectWindowSwitching();
````
###  Keystroke Logging
Tracks keystrokes during the exam to monitor suspicious behavior, such as using keyboard shortcuts for cheating.

**How it works:** 
Logs every keypress event.

**Usage:**
````javascript
ProctoringLibrary.initLogging((key) => {
  console.log(`Key pressed: ${key}`);
});
````