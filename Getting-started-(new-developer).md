Here's detailed instructions on how to set up a fresh machine (assuming a Windows PC, not Mac) to build Power Planner.

# 1. Install Visual Studio 2022

The [community version](https://visualstudio.microsoft.com/downloads/) should be fine. When installing, make sure to select the following two workloads...

* Universal Windows Platform
* Mobile development with .NET (Xamarin)

![Workloads](https://user-images.githubusercontent.com/13246069/63476440-b4f86800-c435-11e9-8c40-5437d1554f2f.JPG)

That's it!

## Optional: Enable Windows Hyper-V

If you're going to build the Android app AND want to use the emulator rather than your physical device, you need to enable Hyper-V...

1. Open Start, search for "Turn Windows features on or off"
2. Enable "Windows Hypervisor Platform"


# 2. Install GitHub for Desktop

This is sometimes my preferred Git client, you can use something else if you'd like. Install it here: https://desktop.github.com/


# 3. Install git

You'll need command-line git access, so install git if you haven't: https://git-scm.com/downloads

**REBOOT** after installation, otherwise git won't be in your command path.


# 4. Clone repository

Go to https://github.com/powerplanner/powerplannerapps and click **Clone or Download** and then click **Open in Desktop**. Complete cloning in the desktop app.

# 5. Create a topic branch

Create a new branch for your work. The most popular naming convention is `yourusername/yourfeature`.

![image](https://user-images.githubusercontent.com/13246069/92531069-79684180-f1e2-11ea-8f12-82f95d763f8e.png)

# 6. Clone submodules

In the GitHub Desktop app, go to Repository -> Open in Command Prompt

![image](https://user-images.githubusercontent.com/13246069/63476716-f50c1a80-c436-11e9-840d-fd90dfe06eae.png)

Then, in the command prompt, type

```
git submodule update --init --recursive
```

Go ahead and close the command prompt.


# 7. Apply secrets

First, you have to allow PowerShell scrips on your PC...

Open PowerShell as an admin, and execute...

```
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

Then, in the GitHub Desktop app, go to Repository -> Show in Explorer

![image](https://user-images.githubusercontent.com/13246069/63476772-2edd2100-c437-11e9-8c75-f2851be58aab.png)

Then, right click **ApplySecrets.ps1** and click **Run with PowerShell**.

![image](https://user-images.githubusercontent.com/13246069/63476828-6cda4500-c437-11e9-83a5-5bb623b562f8.png)


# 8. Open the solution

Launch **PowerPlannerApps.sln** (ignore the UWP solution, even if you're developing UWP, it's just for the build server).


# 9. Select startup project and deploy!

![image](https://user-images.githubusercontent.com/13246069/63477029-1e797600-c438-11e9-8d8d-17acac215af1.png)

Make sure correct configuration and start up project is selected. You'll be able to build and deploy Android and Windows (UWP), but you won't be able to build or deploy iOS (that requires a Mac computer).

## UWP

1. Set the start up project to `PowerPlannerUWP (Universal Windows)`, and ensure the build config is set to `Debug` and architecture is one of `x86` or `x64`
1. Click **Local Machine** to deploy!


## Android

1. Set the start up project to `PowerPlannerDroid`, and ensure the build config is set to `Debug (Droid)` (important that it must be the `(Droid)` config) and architecture is `Any CPU`
1. Click **Local Machine** to deploy!


## iOS

1. Set the start up project to `PowerPlanneriOS`, and ensure the build config is set to `Debug` and architecture is `Any CPU`
1. Note that you'll also need a Mac paired with Visual Studio for Mac and XCode
1. Click **Local Machine** to deploy!