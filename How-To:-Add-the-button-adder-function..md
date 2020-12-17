Today we are going to add a menu to a plugin.

**_Requirements:_**
- A copy of EzCar
- A Windows 10 computer
- A plugin source-code

**_Steps:_**
1. Copy the example below.
```cs
public void ButtonAdder(System.Windows.Forms.Button btn)
{
    // You need this no matter what. It uses the function below.
    btn.Click += button_Click;
}

public void button_Click(object sender, EventArgs e)
{
    MessageBox.Show("This is a test!");
}
```
2. Open up your "Starter.cs".</br>&nbsp;\
![Starter Class](https://i.imgur.com/yuV6ieg.png)<br/>
3. Paste in the example near the bottom.<br/>
![Paste Example](https://i.imgur.com/dhnBoce.png)<br/>
4. Change your interface at the top to "PluginImplementerButton" or "PluginImplementerAll" (you will need button aswell).<br/>
![Button Implementer](https://i.imgur.com/RwWqktU.png)<br/>
![All Implementer](https://i.imgur.com/coIEsf1.png)<br/>
5. Build/Compile the plugin and copy the DLL to EzCar.<br/>
![Compiling DLL](https://i.imgur.com/iNy821Z.png)<br/>
6. You will know it works, if it is in under settings in plugins.<br/>
![Button in plugin list](https://i.imgur.com/X9BYg7H.png)