Are you having the issue where console windows pop up and disappear?

Then this guide is for you.

Typically this happens either through an application installed on the system that has a command-line utility in one of the Startup categories... or a command-line utility that is being deployed to your system that is managed by your company or school's IT department.

If you do `gpedit.msc` and then set the process launch/exit auditing policies… you might be able to go check the event logs after you see those pop up and get an idea of what ran and started them.

Here’s how to do it:

1.	Set Audit Process Creation and Audit Process Termination under this node of your local computer policy

![image](https://user-images.githubusercontent.com/18221333/138762735-51c1fa49-75a0-41e3-a796-638444858616.png)
 
2.	Set this to Enabled under the Audit Process Creation area of Administrative Templates
 
![image](https://user-images.githubusercontent.com/18221333/138762814-7d3a0c08-54a9-4cd5-a473-f74d8b345283.png)

3.	Then look in eventvwr.msc in the System node after you see this stuff pop up to see what launched and exited and with what command line to see where it came from. Event 4688 is process creation. Event 4689 is process exit. You should see a chain like this one for a defterm startup:
a.	Command line tool starts
 
![image](https://user-images.githubusercontent.com/18221333/138763043-452670f4-4558-4b04-b1b3-1d5ff75e1b80.png)

b.	OS conhost starts to host it

![image](https://user-images.githubusercontent.com/18221333/138763184-b4c2a207-af62-4d76-a5dc-11419787aa00.png)

c.	Terminal package conhost replacement (openconsole.exe) starts to takeover work from inbox conhost.exe

![image](https://user-images.githubusercontent.com/18221333/138763310-43265baa-ebf5-4aef-a25e-7bf404ab3115.png)
 
d.	Terminal starts

![image](https://user-images.githubusercontent.com/18221333/138763403-0c63e354-2ab1-4e00-91d7-08abb066feb4.png)
 
4.	When we’ve figured it out, turn auditing off again.


