
## **Installation Guide**
Follow these steps to set up and run EventLink:

### **1. Install Dependencies**
Ensure you have **Node.js** and **Expo CLI** installed.

**Install Node.js globally:**
https://nodejs.org/en

**Install Expo CLI globally:**
`npm install -g expo-cli`

**Install the Expo Go App on your Device:**
This allows you to view the app with changes in real time. 
https://apps.apple.com/us/app/expo-go/id982107779

### **2. Clone the project and navigate to the directory in the project's terminal**
`git clone https://github.com/jennysdao/EventLink.git`

`cd EventLink`

### **3. Install Local Dependencies**
`npm install`

If you encounter dependency conflict issues when installing, use `npm install --legacy-peer-deps`

If you encounter permission issues when installing anything, use `sudo` before the command, such as:

`sudo npm install --legacy-peer-deps`


### **4. Run the Application**
`npx expo start`

If you encounter an issue when trying to start up the app, run  `npx expo start --c` to clear the module cache.

If you encounter a permission issue when trying to start up the app, run `sudo npx expo start --c`.

The terminal will prompt you a QR code to scan with your device's camera to open the app. You can also press 'w' to view the app in a local host window. (For best results, run it on a mobile device!)
