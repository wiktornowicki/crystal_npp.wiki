# Install Crystal
While it is easy to do that, it may be a bit confusing. Luckilly for you, I can explain it for Wine users, pre-Vista users and regular Windows users.

## Modern Windows (Vista - 10) 
    1. Hold down Windows + R keys on your keyboard. Once the "Run" box appears, type in "%appdata%\Notepad++".
    2. If you didn't do it yet, open your Downloads folder in a new window. Copy the Crystal.xml file from Downloads. If the Notepad++ directory doesn't have a "themes" folder, create it and paste the Crystal file there.
    3. Restart Notepad++.
    4. Go to Settings > Style Configurator...
    5. Open the scroll list and select Crystal from it, and then press "Save & close".
    6. Ta-da! Now you have Crystal selected as your Notepad++ theme! Enjoy!

## Wine
    1. Copy the file in your file explorer.
    2. If the explorer doesn't display hidden folders, enable this option and navigate to your /home/username directory.
    3. Enter the .wine folder.
    4. Follow the given path: drive_c/users/username/Application Data/Notepad++.
    5. If the "themes" folder doesn't exist, create it and paste Crystal file there.

    NOTE: If your Linux distro doesn't have the Consolas font installed, either download and install it or choose a Monospace font of your preference in Style Configurator, and once you find one, trigger the "Enable global font" switch.

    6. Follow steps 3-5 from the modern Windows tutorial above (optionally follow the sidenote).
    7. This should do the trick, I suppose. So enjoy your new theme!

## Legacy Windows (NT 4 - Windows Server 2003 R2)
    1. Copy Crystal.xml from the directory to which you saved it.
    2. Navigate to your profile's Application Data directory (%appdata% should do the trick).
    3. Enter the Notepad++ directory.
    4. If there isn't a "themes" folder, create it.
    5. Paste the Crystal file into the "themes" directory.
    6. Follow steps 3-5 from the modern Windows tutorial.
    7. Congrats, you got your theme installed! Enjoy!

### Please note that I could not capture screenshots of Linux and Win2003 and before, as the device with these OSes is currently unavailable. However, the instructions should be sufficient.