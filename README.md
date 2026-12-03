# Custom-Loading-Screen-V0.1.0-Documentation
Unreal Engine Custom Loading Screen V0.1.0 Documentation
![image](https://github.com/user-attachments/assets/ff4993b2-0adc-4c1f-a846-9e2b4dfbbbe9)
## Contents
- [About](#about)
- [Warning](#warning-anchor-point)
- [Features](#features)
- [Setup](#Setup)
- [How To Use](#how-to-use)
    - [Single Loading Screen](#single-loading-screen)
    - [Multiple Loading Screens](#multiple-loading-screens)
    - [Loading Screen Interface](#loading-screen-interface)
        - [Fonts](#fonts)
        - [Startup And Loading Screen Settings](#startup-and-loading-screen-settings)
        - [Preview Screen](#preview-screen)
            - [Text](#text)
            - [Border](#border)
            - [ProgressBar](#progressbar)
        - [Localization Settings](#localization-settings)
        - [Loading Screen Save](#loading-screen-save)
    - [Nodes](#nodes)
        - [Change Loading Screen](#change-loading-screen)
        - [Get Loading Screen](#get-loading-screen)
        - [Stop Loading Screen](#stop-loading-screen)
    - [Examples](#examples)

## About
A customizable loading screen that can be quickly configured and runs on the Unreal Engine Movie Player system.

## :warning:Warning <a name="warning-anchor-point"></a>
- Please remember, this plugin is <ins>Beta</ins>! You may encounter bugs, please report them on [Discord](https://discord.gg/zQNzDdxnTr).<br/>
Also if you have a questions you can ask the discord or social media accounts @akcrowngames.<br/>
If you have a picture or video, It may take me less time to fix this.
- This plugin is not compatible with only C++ projects. It is managed with blueprint.
- This plugin runs on the client side; therefore, no issues were encountered during multiplayer tests.
- Your Custom Loading Screen Save file location `Your Project File->Config->CustomLoadingScreenSave`.

Supported Platforms:
- Windows

## Features
- You can customize the loading screen as you wish via the interface.
- You can create multiple loading screens and switch between them during the game.
- You can localize the text on the loading screen using the `Unreal Engine Localization Dashboard`. ⚠️ Please review the [Localization Settings](#localization-settings) first.
- Client side plugin, no issues were encountered during multiplayer tests.

## Setup
- After purchasing the plugin from the [FAB](https://www.fab.com/listings/94414fa0-1955-4720-9168-05f87dbdc542) and installing it on the engine, you can enable
the plugin in `Edit->Plugins->Loading Screen->Custom Loading Screen` and restart the engine.

# How To Use
First, there are two different loading screen methods.
- Single Loading Screen: In this mode, the same loading screen is shown during every level transition.
- Multiple Loading Screens: In this mode, you can create multiple loading screens and manually assign a loading screen to each level before creating it.

- ## Single Loading Screen
With this method, you only need to create a loading screen using the Custom Loading Screen interface.<br/>
The created loading screen will be shown during every level transition.

- ## Multiple Loading Screens
ℹ️ Things to Know Before You Start
1. Loading screens are always selected before entering a new level. For example, the loading screen for Level 2 must be selected inside level 1.
2. ⚠️ The last selected loading screen will be used for every level transition until you select a different one using the Change Loading Screen node.

This method is a little more complicated. You will still create loading screens using the Custom Loading Screen interface.<br/>
- First, create a default loading screen in case something goes wrong. Then, export to `Your Project Folder -> Config Folder`.<br/>
When exporting a loading screen, <ins>don't forget to give it a name. Do not use spaces or special characters in file names</ins>!<br/>
You can now create and export as many loading screens as you want using the same method.
<ins>When you are finished, import the default loading screen you created earlier. The loading screen currently shown in the interface is always selected as the default loading screen</ins>.
- Selecting a Loading Screen<br/>
After creating your loading screens, you can choose which one to use with `[Change Loading Screen](#change-loading-screen) node`. My recommend method;<br/>
For example, let's say you want to travel from Level 1 to Level 2. To reduce freezing during the level transition, the loading screen needs to be cached before the transition starts.
For this reason, I recommend selecting the loading screen for Level 2 at the beginning of Level 1. To do this:
1. Open the Level Blueprint for Level 1.
2. Find the Event BeginPlay node and connect the Change Loading Screen node.
3. Enter the name of your chosen loading screen in the `Loading Screen File Name` field.

Important Things to Consider there is has some limitations.
1. Using a different loading screen for the Main Menu<br/>
If you want to show a different loading screen when the player clicks the Main Menu button, you must place the Change Loading Screen node before the Open Level node that is triggered by the button.
2. Loading Level 2 directly<br/>
If the player loads Level 2 directly, the loading screen selected for Level 2 will not appear automatically.
To fix this, you need to save the selected loading screen using `Unreal Engine's SaveGame Blueprint`.
For more information, please check the [Loading Screen Save](#loading-screen-save) section.

# Loading Screen Interface
![Loading Screen Interface](https://github.com/user-attachments/assets/5c06eeb7-b5e8-4ce0-b8a2-37e6e7a0b0e8)<br/>
Loading Screen Preview<br/>
In this section, you can add some items to your loading screen and edit their properties using the panel on the right side of the screen.<br/>
⚠️ Any changes you make in this section are saved automatically. However, to save your Startup Screen and Loading Screen settings, you must click the Save button!

## Fonts
![Fonts](https://github.com/user-attachments/assets/7f8361b1-fdd0-4c6d-850a-36664c982a86)<br/>
After importing your own fonts into Unreal Engine, you can select them from this section and use them for any text item.<br/>
Roboto is added by default. If you cannot see it, click the Reset button to restore it.<br/>
⚠️If you are using multiple loading screens and any of them uses a custom font, that font must always be included in the Fonts list.

## Startup And Loading Screen Settings
![Startup And Loading Screen Settings](https://github.com/user-attachments/assets/f5a07a99-32de-472d-a9c8-a30aae4f4584)<br/>
ℹ️ Videos displayed on the screen must be in <b>Bink</b> or <b>MP4</b> format. Bink format offers better performance for game engines.<br/>
- First, place your video file in the following folder: `Your Project Folder -> Content -> Movies Folder`<br/>
Next, copy the name of the video you want to display (without the file extension) and enter it in the Movie Name field in the interface.<br/>
- Movie playback type;<br/>
<b>Normal</b>: The video continues playing until it finishes, even if the level has already loaded.<br/>
<b>Looped</b>: The video keeps restarting until the level is fully loaded. As soon as loading is complete, the video stops immediately.<br/>
<b>Loading Loop</b>: Even if the level finishes loading, the video continues playing until the current playback reaches the end. Then it stops.<br/>
- Stop Mode;<br/>
<b>Wait for Any Key</b>: The loading screen will remain visible until the player presses any key.<br/>
<b>Wait for Load to Complete</b>: The loading screen will close automatically as soon as the new level has finished loading.<br/>
<b>Wait for Timeout</b>: The loading screen will remain visible for the time specified in Screen Timeout. When the time runs out, the loading screen will close even if the new level has not finished loading yet.<br/>
<b>Wait for Manual Stop</b>: The loading screen will remain visible until the `Stop Loading Screen` node is triggered somewhere in the new level.<br/>
- <b>Screen Timeout</b>: This option is only available when `Stop Mode is set to Wait for Timeout`.
The loading screen will remain visible for the specified number of seconds and will close when the time runs out.
-1 is the minimum value and has no effect.

# Preview Screen
![Preview Screen](https://github.com/user-attachments/assets/ba0012ac-e086-45c9-9f81-4ebfa1a855a7)<br/>
The Preview Screen is an interface where you can customize your loading screen. It works similarly to the User Widget interface.<br/>
There are several items you can add such as Text, Border and Progress Bar. When you add an item, you can select it and view its properties in the Properties panel on the right side.<br/>
All items share some common settings, which work just like the settings in User Widgets. These settings are:<br/>
- <b>Anchor Point</b>: Determines where the item is attached to the screen.
- <b>Pivot</b>: Defines the item's center point, shown as a red dot.
- <b>Position</b>: Allows you to move the item anywhere on the screen by setting its distance from the anchor point.
- <b>Z Order</b>: Determines which items appear in front of or behind other items. Higher values appear on top.

## Text
![Text](https://github.com/user-attachments/assets/07ca0396-c7d9-4bed-af28-8b17e440832f)<br/>
Click the + button next to the Text Block to add multiple text items. You can add up to 9 text items.<br/>
After adding them, you can set their playback order sequential or random and choose how often the text changes.<br/>
In the Font Family section, you can select one of the fonts you have added.<br/>
⚠️ The selected font must always be included in the Fonts section, even if it is not used by any other loading screen.<br/>
Loading Complete Text: Sets the text that will appear when the new level has finished loading.<br/>
Localization Text: Allows you to use Unreal Engine's Localization Dashboard. For more information, please check the [Localization Settings](#localization-settings) section.<br/>

## Border
![Border](https://github.com/user-attachments/assets/58cf767c-4bb6-40eb-808e-e9267b8bd074)<br/>
For the Border item, you can set its width, height, rotation, and border color.

## ProgressBar
![ProgressBar](https://github.com/user-attachments/assets/80c97c0a-4b28-424d-8d2f-97b8aa00d5ad)<br/>
The progress bar is actually simulated. It works in three stages:<br/>
1. Fast Progress: The bar fills quickly at the beginning.
2. Slow Progress: When it reaches the first target value, it slows down until it reaches the second target value. Then it stops.
3. Loading Complete: When the new level finishes loading, the bar immediately jumps to 100%.

Currently, the progress bar has very limited settings. I will try to improve its controls in future updates.<br/>
You can also customize the bar's Fill Type and Colors however you like.<br/>

## Localization Settings
![LocalizationSettings](https://github.com/user-attachments/assets/7c74bb1f-fbbf-4687-9cc9-cfc0839bc7dd)<br/>
After enabling Localization Text, you will see IDs in the Text Block section. Each ID uses the name of its text item.<br/>
ℹ️Every text item has its own ID. This means that if you create another text item with the same name in a different loading screen and enable Localization Text, its localization settings will be loaded automatically.<br/>
![DashboardSettings](https://github.com/user-attachments/assets/988fda88-0c86-4f6e-a92b-e587c79fef99)<br/>
Setting Up Localization. After enabling Localization Text, follow these steps:<br/>
1. Open the Localization Dashboard.
2. Enable <b>Gather From Packages</b>.
3. Add <b>Include Path Wildcards</b>.
4. Paste the following path into the empty field: `Plugins/CustomLoadingScreen/Content/*`
5. Click <b>Gather Text</b>.

After completing these steps, you will be able to find your text entries in the Localization Dashboard.<br/>
ℹ️If you encounter any problems, you can also set the translations manually using the String Table located here:<br/>
`Plugins or Engine Plugins/CustomLoadingScreen/CustomLoadingScreenContent/Localization` Just be careful when setting the IDs.

## Loading Screen Save
Saving and Loading the Selected Loading Screen<br/>
![LoadingScreenSave](https://github.com/user-attachments/assets/2da2b702-2fe3-487f-9b2e-0dc7aded656c)<br/>
First, add a String variable named Loading Screen to your SaveGame Blueprint.<br/>
Saving the Loading Screen:<br/>
![LoadingScreenSave](https://github.com/user-attachments/assets/b5b51b52-49fc-497a-9194-228305c1f061)<br/>
When the player clicks the Save Game button, use the `Get Loading Screen` node to update the Loading Screen variable.
This allows you to save the last used loading screen.<br/>
⚠️The `Get Loading Screen` node only returns the name of the last displayed loading screen.<br/>
Loading the Saved Loading Screen:<br/>
![LoadingScreenSave](https://github.com/user-attachments/assets/5092d2d0-d4cb-4c17-a138-47bca23a94bd)<br/>
When the player clicks the Load Game button, Get the Loading Screen variable from your save file.
Pass its value to the `Change Loading Screen` node.<br/>
After that, use the `Open Level` node to start loading the target level.<br/>
⚠️You must perform these steps in this order. This ensures that the correct loading screen is selected and displayed before the new level starts loading.

# Nodes
## Change Loading Screen
![ChangeLoadingScreen](https://github.com/user-attachments/assets/9024c4c9-ce14-4f9f-99ab-51c5efeaf9d6)<br/>
⚠️You must use this node before changing levels❗<br/>
Enter the name of your created loading screen in the <b>File Name</b> field. The selected loading screen will be displayed when you travel to the next level.<br/>
To use your default loading screen, simply enter `Default` in the File Name field.<br/>
ℹ️If possible, try to use this node as early as possible in the current level.<br/>
Example: Use this node in the Event BeginPlay of Level 1. This way, the selected loading screen will be displayed when transitioning to Level 2.
Using the node this way can help reduce freezing during level transitions and slightly improve performance.

## Get Loading Screen
![GetLoadingScreeb](https://github.com/user-attachments/assets/6344f13f-2121-4b5d-b0f5-af5cb2b08e6b)<br/>
Returns the name of the <ins>last displayed</ins> loading screen.

## Stop Loading Screen
![StopLoadingScreen](https://github.com/user-attachments/assets/82c99ed1-8f1a-40bf-909a-5ce8cd1c3558)<br/>
If the loading screen's <b>Stop Mode</b> is set to <b>Wait for Manual Stop</b>, it will remain visible after entering the new level until this node is triggered.
