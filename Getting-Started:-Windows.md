1. Download/install Android Studio

   A. Download installer (android-studio-ide-181.5014246-windows.exe):

      [https://developer.android.com/studio/](https://developer.android.com/studio/)

   B. Run the installer, accept the defaults.
   C. Shut down Android Studio. This is important
      because otherwise it will not to find git.

2. Download Git

   1. Browse to:

             https://git-scm.com/download/win

   2. Click "Save file"
   3. Run the installer.
   4. Use the defaults except when prompted for an editor.
   5. When prompted for an editor. Choose one that you want.
      If you don't know what to choose, choose "Notepad++"
      If it is not installed, you will have to click a blue
      link to install it. The link will take you to a download
      page.
   6. Continue installing git. Again, defaults are ok.

3. Get the shared robot code into Android Studio

   1. Start Android Studio, click on "Check out project from Version Control".
   2. Select "Git".
   3. Click "Log in to GitHub..."
   4. Click "Create API Token"
   5. Enter your github username and password.
   6. Click "Login"
   7. Enter the URL:

      https://github.com/rr14382/robot_code.git
      
   8. Click "Test". It should be successful. If it can't find git
      stop and restart Android Studio and try again.

   9. Once the test is successful, click "Clone".

      1. Accept the defaults.
      2. Android Studio will try to build the project.
         If it can't find something, it will present you with a
         blue link. Click the link to install the missing component.
         It may look like Android Studio is not doing anything, but you
         should see an indication that it is working. It might say:
         "2 processes running". You will also see "spinning disks".

      3. When the build is complete you will see a message like:

               `Configuration 'compile' is obsolete...`

         You can ignore it.
        
4. Disable Instant Run in Android Studio
    1. Go to File | Settings
    2. Click on Buid, Execution, Deployment | Instant Run
    3. Uncheck "Enable Instant Run"

5. Create a new Git branch where you can work. In Android Studio:

    1. Go to VCS |  Git | Branches | New Branch
    2. For a branch name use a short, memorable string containing your name.
    3. Go to VCS | Git an click "Push".

You are now ready to start working with the code.
