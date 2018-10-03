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

   A. Start Android Studio, click on "Check out project from Version Control".
   B. Select "Git".
   C. Click "Log in to GitHub..."
   D. Click "Create API Token"
   E. Enter your github username and password.
   F. Click "Login"
   G. Enter the URL:

      https://github.com/rr14382/robot_code.git
      
   H. Click "Test". It should be successful. If it can't find git
      stop and restart Android Studio and try again.

   I. Once the test is successful, click "Clone".

      1. Accept the defaults
      2. Android Studio will try to build the project.
         If it can't find somehting, it will present you with a
         blue link.