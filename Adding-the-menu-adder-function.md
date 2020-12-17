Today we are going to add a menu to a plugin.

**_Requirements:_**
- A copy of EzCar
- A Windows 10 computer
- A plugin source-code

**_Steps:_**
1. Copy the example below.
```cs
public void MenuAdder(ToolStripMenuItem tsi)
{
    ToolStripMenuItem subItem = new ToolStripMenuItem("test");
    subItem.Click += SubItem_Click;
    tsi.DropDownItems.Add(subItem);
}

private void SubItem_Click(object sender, EventArgs e)
{
    MessageBox.Show("Test");
}
```
2. Open up your "Starter.cs".
![Starter Class](https://i.imgur.com/yuV6ieg.png)
3. Paste in the example near the bottom.
![Paste Example](https://i.imgur.com/rdkDW2V.png)
4. Change your interface at the top to "PluginImplementerMenu" or "PluginImplementerAll" (you will need button aswell).</br>
![Menu Implementer](https://i.imgur.com/E7dQFQ1.png)
![All Implementer](https://i.imgur.com/coIEsf1.png)
5. Build/Complie the plugin and copy the DLL to EzCar.
![Compiling DLL](https://i.imgur.com/iNy821Z.png)
6. You will know it works, if the music form has a menu at the top.
![Menu at the top](https://i.imgur.com/LaKd6yc.png)