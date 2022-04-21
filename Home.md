# Welcome to the webview-app wiki! :page_facing_up: 
## Get started
### :one: Requirements
* Flutter & dart you can follow the installation documentation [here](https://docs.flutter.dev/get-started/install)
* Android studio you can download it from [here](https://developer.android.com/studio)

> :grey_exclamation: if you want to use **visual studio code** make sure to install **android sdk manager**
* Android device you can use your own device by enabling USB Debugging or setup an android virtual device via **AVD manager**

![dart](https://img.shields.io/badge/Dart-2.16.2-blue.svg)
![Flutter](https://img.shields.io/badge/Flutter-2.10.4-blue.svg)
![Android](https://img.shields.io/badge/Android-Studio-darkgreen.svg)
![Sdk](https://img.shields.io/badge/minPlatforme-20-darkgreen.svg)
### :two: Download source code
* - **Direct download** Download the code source zip file and extract it
  - **Via git** use the command `git clone https://github.com/mohamedaouam/webview-app.git` 
* Open terminal in the project directory and run `flutter pub get`
### :three: Customize 
you can customize the application in the file `lib/parameters.dart`.
> you will find more details about `parameters` below.
### :four: Launcher icon & splash screen 
#### :four: :arrow_forward: :one: Launcher icon
* Make your icon in [Icon kitchen](https://icon.kitchen/) 
* Extract the 512px icon to `assets/easy_name.png`
* Open `pubspec.yaml` and edit line 103 
`image_path: "assets/easy_name.png"`
* Open terminal in the project directory and run `flutter pub run flutter_launcher_icons:main`
#### :four: :arrow_forward: :two: Splash screen
* Copy tour image to `assets/` 
* Open \pubspec.yaml` and edit lines 97 , 98 where 
 - **color** is the background color in Hexadecimal
 - **image** path to your image ex : `assets/logo.png`
* Open terminal in the project directory and run `flutter pub run flutter_native_splash:create` 
## Parameters
|DIALOG_REJ_TEXT | String |to cancel app exit| 
|DIALOG_ACC_TEXT | String |to exit the app|
|DIALOG_TEXT|String| When you click back button and there is no page to go back a dialog box appear to ask to quit the app |
|--- | String |---|
|--- | String |---|

|   Parameter	|   Type	|   Default	|   Description	|
|---	|---	|---	|---	|
|   APP_TITLE	|   String	|   APP_TITLE	|   Application title	|
|   INIT_URL	|   String	|   [@mouhamedaouam](https://github.com/mohamedaouam/)	|   Home page **url** make sure to include **https**	|
|   DIALOG_REJ_TEXT	|   String	|   Voulez-vous quitter l'application	|   When you click back button and there is no page to go back a dialog box appear to ask to quit the app	|
|   DIALOG_REJ_TEXT	|   String	|   Non	|   To cancel app exit	|
|   DIALOG_ACC_TEXT	|   String	|   Oui	|   To exit the app	|
|   ER_HTEXT	|   String	|   Ooops!	|   Network error H1 text	|
|   ER_PTEXT	|   String	|   Veuillez vérifier votre connexion internet.	|   Network error message	|
|   ER_BTNTEXT	|   String	|   Réessayer	|   Network error button text	|
|   APPBAR_BACKGROUND	|   Color	|   Color(0xFFFFFFFF)	|   Top spacing color	|
|   TOP_SPACING	|   double	|   20	|   Top spacing height	|
|   NE_BACKGROUND	|   Color	|   Colors.white	|   Network error screen background	|
|   NE_ICON_COLOR	|   Color	|   Colors.blue	|   Network error icon color	|
|   NE_HEADING_COLOR	|   Color	|   Colors.blue	|   Network error H1 color	|
|   NE_TEXT_COLOR	|   Color	|   Color(0xFFB3B3B3)	|   Network error message color	|
|   NE_BTN_COLOR	|   Color	|   Colors.blueGrey	|   Network error button color	|
|   NE_ICON	|   IconData	|   Icons.wifi_off_rounded	|   Network error icon for more icons check google icons	|

## Publish application
> :grey_exclamation: Edit the file `android/app/build.gradle` line 45 change the applicationId .

Follow the flutter instruction to deploy your application [Flutter deployement](https://docs.flutter.dev/deployment/android)

---
Documentation created by :bust_in_silhouette: **Mohamed AOUAM**        |     All rights reserved 2022 :copyright:  