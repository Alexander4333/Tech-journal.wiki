## ESXi Configuration: Creating Data Stores and vSwitches

## [Adding a vSwitch](#Adding-a-vSwitch)

## [Creating a Data Store](#Create-a-Data-Store)

### This section assume you have already installed ESXi on you hardware.

Log on to your ESXi console from your browser directly to the IP of your hardware.


You should see this screen.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/ff5c6680-4e66-40b2-a832-1ef91d8aa864)

Log in with the root password you set up earlier. To get this screen.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/db4b53a8-f0e5-4830-a5fc-53b1a4f34b46)

## Adding a vSwitch

### From the landing page select Add a vSwitch.  Give it the name of your choice and and MTU size (normally 1500)

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/ffa87f7c-ee7c-43e6-b800-aacf06746f18)

### Result of successful switch addition

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/2a2dc9ba-4d97-4de6-bf69-8f0c024e9cc8)

## Add a port group to the switch.  Usually give it the same name as the switch but not required.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/b0ea891f-da43-4c1f-8333-6fb2f86fa4ec)

### You can have multiple port groups on a switch.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/9a1e2af1-9ab6-48b0-95f5-94db404d87d8)

### When complete note the switch diagram on the page.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/65ab66fe-699f-4727-87e2-533e813e74ac)

## Create a Data Store

Go to the storage section and follow the prompts to create a new data storage.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/954f5425-32b3-4871-b2f7-77cd9587af74)

When complete it will look like this.

![image](https://github.com/warbeagle/Cyber-Wiki/assets/91958725/1741d3c2-d39a-4c2d-b61c-e209fbe75099)