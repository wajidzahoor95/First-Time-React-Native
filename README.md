React Native Setup & Course:
1.	React Native simple setup (without Android Studio, only using VS Code):
o	Search on Google for "Install VS Code" and install it.
o	Search on Google for Node.js, download and install it on your system.
o	Install the required extensions and libraries in VS Code.
o	Create a main folder for your React Native projects. Inside it, create a project folder (e.g., firstproject) and open it in VS Code.
o	Go to the official React Native documentation: https://reactnative.dev/docs/environment-setup, read the instructions, and follow them.
2.	Install and set up React Native using the terminal in VS Code:
o	Run:
npx create-expo-app@latest
This will start the installation process.
o	Or create a project with a specific folder name:
expo init projectname
o	To open the created folder:
cd foldername
o	Alternatively, you can run this one-line command to create the folder and project together:
npx create-expo-app@latest ./
o	After installation, start your project with:
npx expo start   OR   npm start
o	This command will allow you to run the app on your mobile device using the Expo Go app (Android or iPhone). Install the Expo Go app on your phone, open it, tap Scan, and scan the QR code shown in the VS Code terminal.
o	You can also run the app in your browser using the localhost address shown below the QR code in the terminal.
3.	Cleaning the default app and starting fresh:
o	After your demo app is running, you can clear unnecessary files by running:
npm run reset-project
o	Then restart your app:
npx expo start   OR   npm start
4.	Main folder structure:
o	The main folder is usually named app.
o	The main file is typically index.tsx or App.js.
o	Other files and components will be imported into this main file.
5.	Building the application:
o	Install the EAS CLI:
npm install -g eas-cli
o	Create an account at expo.dev before building.
o	To build an Android app:
eas build -p android
o	(Different commands are used for iOS.)

Example Project 1: Calculator

