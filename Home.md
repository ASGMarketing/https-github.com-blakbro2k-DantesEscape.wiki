# Welcome to the Dante's Escape wiki!

***

## Getting Started

First I recommend you [download](http://developer.android.com/sdk/index.html) Android Studio as your IDE.  It is based off of IntelliJ which is probably and unarguably one of the best IDE's around.  In this wiki I will mention the steps to get started in working on any pull code requests for design.  Ready to rock? Lets go!

There is no sense in reinventing the wheel here so head [here](http://developer.android.com/tools/studio/index.html) if you wish to read up about Android Studio.

## Introduction to LibGDX

What is libGDX?

It is like XNA game studios for Android developers. It integrates easily into Android Studio, is cross-platform, and is super-fast. For a full detailed list, visit their feature page (http://libgdx.badlogicgames.com/features.html)

-Download libGDX by clicking on the link below.<br/>
http://libgdx.badlogicgames.com/download.html <br/>
Click on the 'Download Setup App' button.<br/>
Once downloaded, run the jar.

-Setting up libGDX<br/>
![libGDX Project Setup](http://giftraining.com/images/libGDX-setup.png)<br/>

You can enter the values above.  This will download all of the dependent libGDX files so that when we check out the current branch from GitHub, we should hopefully limit the issues we run into.

## Project VCS
I set up GitHub to be our version control

https://github.com/ASGMarketing/https-github.com-blakbro2k-DantesEscape.git

## Setting up Android Studio to the Git Repository
How to set up the version control from GitHub

### Android Studio
- First start up AS.
- Navigate to the Home screen. (Close current project if you have one open).
- Click 'Check out project from Version Control'.
- Choose GitHub.
- Enter your login credentials.
-- If you are asked to set up a master, do so.
- Click clone.
- AS will ask you to open the project, click yes.
- It will ask for the Gradle set up, you may use the defaults.

### Eclipse
- comming soon

## Running Builds
### Setting up the build configurations
You can run the desktop version of the core easily thanks to the LibGDX framework.
Lets configure that first.

1. Run Desktop
- Click on Run and select 'Edit Configurations'
- Click on the green '+' to add a configuration type, then select Application
- Name the application as 'Desktop'
- Select 'net.asg.dante.desktop.DesktopLauncher' as the Main class.  (you can use the GUI by clicking on the ellipses)

## Navigating the code
### Open Source Game
- This is code this game was based off of with heavy changes.
- Screens
- Models
- Bob vs ModelGameObject 
## Architecture

