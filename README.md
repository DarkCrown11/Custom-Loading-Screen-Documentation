# Custom-Loading-Screen-V0.1.0-Documentation
Unreal Engine Custom Loading Screen V0.1.0 Documentation

## Contents
- [About](#about)
- [Warning](#warning-anchor-point)
- [Features](#features)
- [Setup](#Setup)
- [How To Use](#how-to-use)
    - [Console Widget](#console-widget)
        - [How To Create Command](#how-to-create-command)
    - [Console Interface](#console-interface)
    - [Nodes](#nodes)
        - [Event Construct Console](#event-construct-console)
        - [Clear Console](#clear-console)
        - [Set Console Input Text](#set-console-input-text)
        - [Get Console Font Size](#get-console-font-size)
        - [Get Input Value From Index](#get-input-value-from-index)
        - [Get Input Message](#get-input-message)
        - [Print Console](#print-console)
        - [Broadcast Console](#broadcast-console)
        - [Get Function List](#get-function-list)
        - [Add Child To Console Log](#add-child-to-console-log)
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
- You can localize the text on the loading screen using the `Unreal Engine Localization Dashboard`. ⚠️ Please review the Localization Documentation first.
- Client side plugin, no issues were encountered during multiplayer tests.

## Setup
- After purchasing the plugin from the [FAB](https://www.fab.com/listings/94414fa0-1955-4720-9168-05f87dbdc542) and installing it on the engine, you can enable
the plugin in `Edit->Plugins->Loading Screen->Custom Loading Screen` and restart the engine. Congratulations, you have completed the setup.

