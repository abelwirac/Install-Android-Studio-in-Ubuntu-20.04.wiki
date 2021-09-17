Android Studio is an Integrated Development Environment (IDE) developed by Google that is used for mobile application development. Android Studio is built on JetBrains IntelliJ IDEA software and is specifically designed for Android application development. Android studio can install on all types of operating systems, including Windows, Mac, and Linux OS. Android Studio was introduced as the replacement for the Eclipse tool, which was the primary IDE used for Android development. Some of the most well-known Android applications were built in Android Studio IDE. This software also features more built-in features that support stability and fast application development.

This article will show you how to install Android Studio in Ubuntu 20.04. Android Studio can be installed in Ubuntu 20.04 via the command line through two different methods:

   1. Using the Android official repository
   2. Using the snap application

****************1. Installing Android Studio with the Official Android Repository****************

You can install Android Studio by adding the Android official repository to the source list in your Ubuntu 20.04.3 system. Before starting the installation, you must first make sure that all the prerequisite Java packages are installed on your system. If these are not installed, then you will need to install the necessary Java JDK packages on your system. Follow the steps below to install Java JDK on your system.
Android Studio development depends on Java JDK packages. Check whether Java is already installed on your system via the following command.

_**$ Java –version**_

![](https://linuxhint.com/wp-content/uploads/2020/07/1-68.png)

If Java is installed on your system, then skip this step. Here, Java is already installed on the Ubuntu 20.04.3 system. Therefore, we do not need to install it on this system again. However, if Java is not installed on your system, you can install Java JDK-16 on your system with the following command:


_**$  sudo apt install openjdk-16-jdk**_


Once installation is complete, move on to the next step.

****************2. Add Official Android Repository****************

In this step, you will need to add the official Android repository to the source list of your system. To do this, enter the following command in the terminal window:


_**$ sudo add-apt-repository ppa:maarten-fonville/android-studio**_


![](https://linuxhint.com/wp-content/uploads/2020/07/2-66.png)

When adding the repository, you will be prompted to press **Enter** to continue and **Ctrl+c** to cancel adding the required repository to your system.

****************3. Update apt System Cache****************

When you have successfully added the Android repository to the source list, then, you will update the apt cache of your system by executing the following command:


_**$ sudo apt update**_


****************4. Installing Android Studio****************

Next, install Android Studio on your system. You can install Android Studio by executing the following command:


_**$ sudo apt install android-studio**_


![](https://linuxhint.com/wp-content/uploads/2020/07/3-61.png)

After entering the above command, it will take time to completely install Android Studio and all its dependencies.

****************Launch Android Studio****************

After successfully completing installation of Android Studio, it is now time to launch this tool on your system to verify that the installation has worked. Click on ‘Activities’ and then type ‘android’ in the application launcher bar. You will see the Android Studio icon appear under the search bar.

Next, you will need to configure the Android Studio components in your system. Click on the Android Studio icon and the following dialog will appear on your desktop.


