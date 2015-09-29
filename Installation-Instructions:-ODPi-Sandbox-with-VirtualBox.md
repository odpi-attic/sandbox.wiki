## Overview

The ODPi Sandbox is delivered as a virtual appliance (http://hortonassets.s3.amazonaws.com/ODP/ODP_Sandbox.ova).  The virtual appliance (indicated by an .ovf or .ova extension in the filename) runs in the context of a virtual machine (VM), a piece of software that appears to be an application to the underlying (host) operating system (OS), but that looks like a bare machine, including CPU, storage, network adapters, and so forth, to the operating system and applications that run on it.

This document describes importing the ODPi Sandbox virtual appliance into VirtualBox. 

## Prerequisites

To use the ODPi Sandbox with VirtualBox the following requirements need to be met:

**Oracle VirtualBox installed**
+ Version 4.2 or later 
+ You can download VirtualBox here: https://www.virtualbox.org/wiki/Downloads

**Host Operating Systems**
+ Host operating system refers to the operating system of your computer.  The following link gives an exhaustive list of operating systems supported to run VirtualBox https://www.virtualbox.org/manual/ch01.html#hostossupport.

**Hardware** (The newer the hardware the better)
+ **CPU** - A 64-bit machine with a multi-core CPU that supports virtualization.  Please look into your operating system’s documentation to verify if you are running a 64 bit OS.  Below are references for Mac OS X and Windows. 

+ Windows article: http://windows.microsoft.com/en-us/windows7/32-bit-and-64-bit-windows-frequently-asked-questions
+ Mac OS X: https://support.apple.com/en-us/HT3696

+ **BIOS** - Has been enabled for virtualization support.  Please contact your specific computer vendor to determine how to enable/verify this feature in your machine’s BIOS. 

+ **RAM** - At least 6 GB of RAM (The more, the better) since the VM itself will need at least 4GB.

More information for hardware requirements for VirtualBox can be found here https://www.virtualbox.org/wiki/End-user_documentation 


**ODPi Sandbox virtual appliance for VirtualBox**

Download the correct virtual appliance file for your environment from 
http://hortonassets.s3.amazonaws.com/ODP/ODP_Sandbox.ova​
file extension for a virtual appliance for VirtualBox should be .ova

## Procedure
The steps provided describe how to import the ODPi Sandbox virtual appliance into VirtualBox.  The screenshots displayed are taken from a Mac OS X machine running the VirtualBox 4.3.x software. 

1. Open the **Oracle VM VirtualBox Manager**

   You can do so by double clicking the icon:

   ![]  
 (https://lh4.googleusercontent.com/MmhFOtc0cXQBLxmivhKnLvlAQiVmGjPVXaeH9Fo8MtUY7motfHHvO2v_qzhag3Hg7lY7QTOE63faOzHQpU7eaBI3Nxr73u-eocKmRe7ETGJFbWYL4s7rbmw90JpZlmNCc3i_NkGZtcnbTKXG)

   On a Mac OS X machine, by default the application is installed within the Applications folder, hence the icon to    
   launch the application can be found there. 

   The **Oracle VM VirtualBox Manager** window opens.

  ![](https://lh3.googleusercontent.com/9sW4WGv07wQlQAeMADVkPdOrnR4oGoX94o7QIntfHYgjhMeRhCBbdpbRwryfWkyqZh-YhBB6LTMF-yK0tZGz2EsqkIUrILvE5FGQz2PGj-4mtvLyZwIS0WUVbVMTzaN3WgIDnpG2iRqSZLR1)


2. Open the **Preferences** dialog window. 
   
   Select **VirtualBox->Preferences**… from the menu bar while the Oracle VM VirtualBox Manager application is in focus. 

   ![] 
 (https://lh5.googleusercontent.com/t4Se7iSrMdMNfPe49JKO7AiAid4sioxLuKXOvAJgAsDHsxTD9Mw5W_EUcOi23c_pf_9jOPmlpysDv6dexxihPTL_x6fLyXoo4UcQOcRrKWvrDk1tjiKp8bO_62Ps9INQbOgRuCET68B9NFpG)


3. Uncheck **Auto-Capture Keyboard** within the Preferences dialog window.

  Select the **Input** icon button from the top of the window first to get to the window containing the **Auto-Capture Keyboard** checkbox.

  ![]
 (https://lh4.googleusercontent.com/P5EFp_RVgshnTVahSyacdsw75pyrT9uWdojpBUBjdd_jCuVv9apWxXIiMxpFwcdaMx9zY4TMELlmZcMQmxjZMnGhS3P0-o0TjwPn8Y9n6aIRTX5FXDHJd3H86cRVkk8SXg4hrpM3NdpwW0Vm)


  Click the **OK** button once done.  This will close the Preferences window. 

4. Open the **Import Appliance** window. 

   Select **File->Import Appliance**… from the menu bar while the Oracle VM VirtualBox Manager application is in focus. 


  ![](https://lh5.googleusercontent.com/ERs7FuCp5fZJXPzPhxIDJRMvI2uldt3n9oxzEvmIwg9DLrJ-Z14kPYZxwT_VFq0oIKQuOkfVB7CZ_rhsdL18qeQMbzEboFMa8RITMvmMFRyIHgRNaV6jTm3qV3cfRmsuUU3ZVOBXJE-ws3Me)


  The **Appliance to Import** dialog window will then display allowing to select the virtual appliance to import.


  ![](https://lh5.googleusercontent.com/r5TIEZj7amgX0lTLiSPpm1Nm21O-sdDnb0G0u9i56ec6s7XNmLqJAoIQAXcD2qOX5BIkhPoHK9Qivq5jqzcHnspUGTbPlOhBixvD3KNISqxgPiFh4Xe2kyIJYTajz2jdTjVwnXuekNHU5gny)



5. Click on the **folder** icon 
   ![](https://lh6.googleusercontent.com/wADwbelCDf92qkDoZQN3_b-SV6fXXjj7AAMcHtsEbVEn6zMf1z-aC_2FX5SZuk6ossIfSV87qdNlbzJrnZ3nhzAKkNdPKRP1PDMvDxdz0ln6LTV9yycG0UPzbwdQPKuodCmSGfA205n7cif9)

  that will open a file dialog window.  Select the virtual appliance file that you downloaded as a prerequisite.  After selecting the file click the **Open** button.


  ![](https://lh6.googleusercontent.com/Upr9aS0G3R7b_pzmWvuNO_pIjOtP3vywCMUDPYxi-K6AKr3-iJ_nhLkkXpkplz9FZJ09LEW2Ve3i3ionOn3mRlFquzvtp3aLH_kxPsYU18mZvothTZWSxYc1Boct8Fhr2F51DXmgY7JS2sue)

  Application settings are now displayed. 
 
  ![](https://lh3.googleusercontent.com/X_SZs8iZeS-KKaD0VZ80227qmul5VHTSR_AV2LT1ghSM1OhawlUrO6kzzHnZ7Q3qpGQCdzViD5_7XuTdhPF2KCiY8aGA4f8Gy-SxSuALi6dC_dZERLG-f4aqhefRbWDOyBmW0TKJfcS_3z1q)








6. Modify Appliance Settings as needed. 

   Within the Appliance Settings section you may wish to allocate more RAM to the virtual appliance.  Setting 8GB of RAM to the ODPi Sandbox virtual appliance will improve the performance.  Make sure you have enough physical RAM on the host machine to make this change. To make the change, click on the specific value to modify and make your edits.  Once finished configuring, click **Import**.




  ![](https://lh4.googleusercontent.com/Z9l1R8gNe-Bnu4BG9wVjaQ-VD0zM33dWn77Q0LTTsuWFIAD0Pg8VSfAPmG30PIhG1rP8pDWKUAHQyOcDJXBijJCL78rTm9lRgsYUeG3g6FGaWeWCwJnGGfk3MGpNf9Xt_XwczxFsLgLDZ3YU)








  Progress of the Import


  ![](https://lh3.googleusercontent.com/xb12mEnyYKawPQR6tVxWRdRYv9xieKCxfOhIlAvHPJtR3rFEm7mkp37giJMBVhux9kFEk7kaVCV9ySCxRx1rfhqdSedSCqolJY2P0GzmKirjwo5UzNuq0Gj-wzOVyFz8Z7xK1SMnmpYPUnNG)


7. Once the import finishes, you are brought to the main Oracle VM VirtualBox Manager screen.  From the left hand pane, select the appliance you just imported and click the green **Start** arrow.


  ![](https://lh6.googleusercontent.com/6beuEaWz3pJSQdi2NvYW4a6mtkmTcRyX5uMTReph48z1YIqU9-I7yBovE7qvO_N3oRjONLJTkAY7yzybbi98h6JTK5Y2J8E1KR25pqMVc_seMyZLkoWK-d7KRyh1v7-yVH-iXk3sUJCwJEa5)


  A console window opens and displays progress bar for bootup.

  ![](https://lh4.googleusercontent.com/R5f1FggNkaYJAPm_ro_rtgrIVfBJjDpfkQJaLdIdpqsqN5Y9wLw64hfvINyXa4_NtPVAovoA7lXU0lVD1Z7nHa73wzQhmbVmlhhGYWnRCsYRgKUBgHwOqqO3S6pfdny9J1yztc7vyxk9yXoj)


  Once the virtual machine fully boots up, the console displays the login prompt. 

  ![](https://lh5.googleusercontent.com/dHzlPhKxie6XGYGhXARbx9S80It7JaN46lgVJct-38xLc8zhhOtOQ9s1aShjTkRlfidAn-_ITcklquyZej0iDDD9sCeb_vI5hrKuAb33jy5NEHUCxoEEct3ogo6JOdLggIGF_AFzCdWfodUG)

  Note:  If you would like to access the shell as root, login: root, password  hadoop.

8. Open your browser and go to http://127.0.0.1:8080  and get the Ambari login prompt. 
 
  ![](https://lh4.googleusercontent.com/jJUAd3qnqtIQTFfx0GD2aAta0TCpSt0Z8m7XpF0_LwSCD0vcX69dTShvDtYnslTrvZZ4VN7oLx5_YEJGI9zXbXSSXh7Y1N0W9pknhL-BQGkMvo8MQvmg0_5felQmcdwAZh-7H0oQJo13fL8M)
 
  User: admin

  Password: admin 

  Enter those credentials and click “Sign In”.  You should be greeted with the Ambari dashboard where you can see the services that are running in your singled node ODPi sandbox. 


  ![](https://lh3.googleusercontent.com/EHG47QtD2UQJUZB5n13TMhtar6BMUsE7qG2ocH736O9y3byZKuVm0JTBTR-NnWmW3pfLNN56cwvBhPoaH_ljcQjfhSXvzSsWrwETEiq0RBJnApuMZvk7uD-cdCOJUQOK-o9TmHTvmuix5Dd0)

  That’s it, you now have a running ODPi single node cluster.   