# Setup
1. Go to https://code.visualstudio.com/ and download and install the stable version for vs code ( the default options should be ok d;) )

2. When launching the application you should see something like <br> [[img/vs_code/image5.png]]

3. Click on the extensions button (see image below) or press `ctrl + shift + x` to install the following extensions:

    * __C/C++__ <br> [[img/vs_code/image16.png]]    
    * __clang-format__ <br> [[img/vs_code/image17.png]]    
    * __cppcheck__ <br> [[img/vs_code/image11.png]]

    
    [[img/vs_code/image15.png ]]

    We use the __c/c++__ extension for code highlighting and simple autocomplete, __clang-format__ is used to help with following our code standard and __cppcheck__ prevents us from using bad practices in c++.
When the extensions are installed we need to reload vs code, this can be doe by pressing `ctrl + shift + p` and typing in `reload` to reload vs code. <br> [[img/vs_code/image10.png]]

4. Click on `open folder...` and open the folder with your module, you should see something like this: <br> [[img/vs_code/image18.png]]

    **Note:** steps 5 - 8 should be done automatically when creating a module (see the development workflow) and only need to be done when there is no **__.vscode__** directory with a **__tasks.json__** file.
5. Go to `Tasks -> Configure Tasks...` <br> [[img/vs_code/image8.png]]

6. Click on `Create tasks.json file from template` <br> [[img/vs_code/image14.png]]

7. Click on `Others` <br> [[img/vs_code/image9.png]]

8. Vs code will create a **__.vscode__** folder with a **__tasks.json__** file. Go to the [tasks.json page](https://github.com/R2D2-2018/R2D2-2018/wiki/task.json) on the wiki and copy the contents of the page into your local file.

9. It’s now possible to run the tasks clicking `Tasks -> Run` Task and the selecting the task that you want to run but by default vs code does not have a keybinding for this. but don’t worry we can add one. Go to `File -> Preferences -> Keyboard Shortcuts`: <br> [[img/vs_code/image1.png]]

10. Open the **__keybindings.json__** <br> [[img/vs_code/image7.png]]

11. Both the Default Key Bindings (left) and your custom Keybindings (right) will be opened. Go to the the [keybindings.json page](https://github.com/R2D2-2018/R2D2-2018/wiki/keybindings.json) and copy the contents from the wiki into your local version.

12. You can now run tasks with `ctrl + shift + F5` (or any other key you entered in the file)

13. Before we can write code we need to setup some things for our extensions, first we the **__c/c++__** extension needs to know where our c++ is located. Create a file in the **__.vscode__** folder named **__c_cpp_properties.json__**. <br> [[img/vs_code/image12.png]] <br> 
Go to the c_cpp_properties.json wiki and copy the contents from the wiki into your local version.
**NOTE:** If your hwlib or compiler are not in the default location you need to change some paths in the **__c_cpp_properties.json__** for your operation system. Note that every path is located twice: once under includePath and once under browse.path. <br> [[img/vs_code/image6.png]]

14. For **__clang-tidy__** and **__cppcheck__** we need to change some usersettings. Press `ctrl + ,` or go to `File -> Preferences -> Settings`. 2 windows will open one with default settings (left) and one with custom settings (right). Go to the the [user settings page](https://github.com/R2D2-2018/R2D2-2018/wiki/User-settings) on the wiki and copy the contents of user settings from the wiki into your local version. <br> [[img/vs_code/image3.png]]

15. **Now everything is setup and you are ready to write c++**

# Tips and tricks (not required)
## Snippets
1. Visual code supports code snippets, go to `File -> Preferences -> User` Snippets and select cpp <br> [[img/vs_code/image2.png]]

2. Add your snipped, e.g.:
```
“hwlib cout": {
    "prefix": "hwlib cout",
    "body": "hwlib::cout << $1 << hwlib::endl;",
    "description": "Log output to console using hwlib cout"
}
```

3. Reload your window (`ctrl + shift + p`)

4. Go to a cpp file and type hwlib select your snipped and press enter <br> [[img/vs_code/image13.png]]

5. Save a lot of time d;) <br> [[img/vs_code/image4.png]]