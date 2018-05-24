# Setup
1. **Note**: This guide assumes that BMPTK++ is ready to go, see [the development workflow](https://github.com/R2D2-2018/R2D2-2018/wiki/Development-Workflow) for BMPTK++ installation. Go to https://code.visualstudio.com/ and download and install the stable version for vs code. ( The default options should be ok )

2. When launching the application you should see something like <br> [[img/vs_code/image5.png]]

3. Click on the extensions button or press `ctrl + shift + x` to install the following extensions:
    [[img/vs_code/image15.png ]]
    * __C/C++__ <br> [[img/vs_code/image16.png]]    
    * __clang-format__ (This extension also requires [clang (5.0.1 is tested)](http://releases.llvm.org/download.html) to be installed) <br> [[img/vs_code/image17.png]]    
    * __cppcheck__ (This extension also requires [cppcheck 1.8.3](http://cppcheck.sourceforge.net/) to be installed) <br> [[img/vs_code/image11.png]]

4.  We use the __c/c++__ extension for code highlighting and simple autocomplete, __clang-format__ is used to help with following our code standard and __cppcheck__ prevents us from using bad practices in c++.
When the extensions are installed we need to reload vs code, this can be done by pressing `ctrl + shift + p` and typing in `reload` to reload vs code. <br> [[img/vs_code/image10.png]]

5. Click on `File -> Open folder...` and open the folder with your module, you should see something like this: <br> [[img/vs_code/image18.png]]

6. **Note:** steps 6 - 9 should be done automatically when creating a module (see the development workflow) and only need to be done when there is no **__.vscode__** directory with a **__tasks.json__** file. Go to `Tasks -> Configure Tasks...` <br> [[img/vs_code/image8.png]]

7. Click on `Create tasks.json file from template` <br> [[img/vs_code/image14.png]]

8. Click on `Others` <br> [[img/vs_code/image9.png]]

9. Vs code will create a **__.vscode__** folder with a **__tasks.json__** file. Go to the [tasks.json page](https://github.com/R2D2-2018/R2D2-2018/wiki/task.json) on the wiki and replace the contents of your local file with the file on the wiki and save it. (You can then close the file)

10. It’s now possible to run the tasks clicking `Tasks -> Run Task...` Task and the selecting the task that you want to run but by default vs code does not have a keybinding for this. but don’t worry we can add one. Go to `File -> Preferences -> Keyboard Shortcuts`: <br> [[img/vs_code/image1.png]]

11. Open the **__keybindings.json__** <br> [[img/vs_code/image7.png]]

12. Both the Default Key Bindings (left) and your custom Keybindings (right) will be opened. Go to the the [keybindings.json page](https://github.com/R2D2-2018/R2D2-2018/wiki/keybindings.json) and replace the contents from local version with the file on the wiki and save it. (You can then close the files)

13. You can now run tasks with `ctrl + shift + F5` (or any other key you entered in the file)

14. Before we can write code we need to setup some things for our extensions, first we the **__c/c++__** extension needs to know where our c++ is located. Create a file in the **__.vscode__** folder named **__c_cpp_properties.json__**. <br> [[img/vs_code/image12.png]] <br> 
Go to the [c_cpp_properties.json](https://github.com/R2D2-2018/R2D2-2018/wiki/c_cpp_properties.json) file on the wiki and copy the contents from the wiki into your local version and save it. (You can then close the file)
**NOTE:** If your hwlib or compiler are not in the default location you need to change some paths in the **__c_cpp_properties.json__** for your operation system. Note that every path is located twice: once under includePath and once under browse.path. <br> [[img/vs_code/image6.png]]

15. For **__clang-tidy__** and **__cppcheck__** we need to change some usersettings. Press `ctrl + ,` or go to `File -> Preferences -> Settings`. 2 windows will open one with default settings (left) and one with custom settings (right). Go to the the [user settings page](https://github.com/R2D2-2018/R2D2-2018/wiki/User-settings) on the wiki and copy the contents of user settings from the wiki into your local version (the right window). <br> [[img/vs_code/image3.png]]

16. **Now everything is setup and you are ready to write c++** (This can be tested by running the build and run Tasks)

# Tips and tricks (not required)

##Doxygen
Doxygen Documentation Generator for VS code
By Christoph Schlosser

## Snippets
1. Visual code supports code snippets, go to `File -> Preferences -> User` Snippets and select cpp <br> [[img/vs_code/image2.png]]

2. Add your snippet, e.g.:
```
“hwlib cout": {
    "prefix": "hwlib cout",
    "body": "hwlib::cout << $1 << hwlib::endl;",
    "description": "Log output to console using hwlib cout"
}
```

3. Reload your window (`ctrl + shift + p`)

4. Go to a cpp file and type hwlib select your snippet and press enter <br> [[img/vs_code/image13.png]]

5. Save a lot of time <br> [[img/vs_code/image4.png]]