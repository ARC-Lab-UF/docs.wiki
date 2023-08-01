# Connecting to the SHREC Servers with NoMachine

NoMachine is a remote desktop tool that uses NX technology, and serves a similar purpose to tools like x2go. It provides a relatively fast desktop environment that allows the user to open GUI applications, e.g., Quartus, Modelsim, etc.

## Installation

Visit the downloads page of NoMachine's website, and download the installer that corresponds to your computer's operating system:
https://downloads.nomachine.com/

For example, this is the webpage for a 64-bit Windows installation:
https://downloads.nomachine.com/download/?id=8

Once the installer has been downloaded, execute it. Accept any conditions, and choose default options unless you want to change the installation directory.

After installation, you'll get the following prompt about restarting your computer. I didn't have to, but feel free to do so if you have any issues.

![nomachine_8 4 2_10_x64 tmp_XnhgXLbMo4](https://user-images.githubusercontent.com/1278350/229315934-c9b88843-d2fc-4182-9f78-c7976aba47c3.png)

Next, run the NoMachine application that was just installed. By default, it runs an NX server on your computer, in case you wanted to access your own computer from elsewhere, like TeamViewer, RealVNC, etc. If you don't want this server running on your computer all of the time, go into `Settings > Server > Status` and click `Shut down the server` When the confirmation pops up, check the `Do not run the NoMachine server at the next startup` checkbox and click `continue`.

Now, we need to add the connection for the server we'd like to connect to. Currently, shrec3 has NoMachine installed for testing. From the main NoMachine menu, click `Add`, as shown below.

![nxplayer bin_RWAGQPF22v](https://user-images.githubusercontent.com/1278350/229315938-34cb6bb6-f564-484c-9fbb-ee9d68176f51.png)

Then, enter the host address you'd like to connect to, as shown below. You should be able to enter whatever you want for the `Name` field, but I like to match the hostname of the machine I'm connecting to.

![nxplayer bin_aTmq9Fdubt](https://user-images.githubusercontent.com/1278350/229315939-2dcdb1bc-8072-4905-a716-6477d6d4d90c.png)

Next, enter your gatorlink username and password, optionally saving the credentials, and press the `enter` key or click `ok`.

![nxplayer bin_fr82lx1xEw](https://user-images.githubusercontent.com/1278350/229315940-4a87a888-f835-48b5-9768-04c9f7aba849.png)

Unless you know otherwise, always have NoMachine create a desktop if there isn't already one created.

![nxplayer bin_QjuiBvuxz7](https://user-images.githubusercontent.com/1278350/229315941-86cd65ba-16eb-4219-88c7-d619bcb3dc67.png)

Most of the settings you can leave default, but I like to check the following box so that I can change the window size and the virtual desktop session changes the resolution accordingly.

![nxplayer bin_rYkLspXZxN](https://user-images.githubusercontent.com/1278350/229315942-f74cfc66-8feb-49d4-8a4c-950e37f0837b.png)

Finally, if everything worked, you should have a GUI desktop window. Open up a Terminal window and you can use commands as if you were connected via SSH, but any GUI apps like Modelsim, Quartus, etc. will open in this window. 

Closing the window should by default save your session, as if you "paused" an x2go session. 

![nxplayer bin_IPY9bHmmxZ](https://user-images.githubusercontent.com/1278350/229315944-867c2187-c9e9-42e6-bf4a-549a35d4b901.png)
