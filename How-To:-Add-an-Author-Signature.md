Today we are going to add a menu to a plugin.

**_Requirements:_**
- A copy of EzCar
- A Windows 10 computer
- A plugin source-code

**_Steps:_**
1. Copy the example below.
```cs
public string AuthorSignature()
{
    return "YOUR SIGNATURE HERE";
}
```
1. Generate signature by clicking [here](https://www.random.org/strings/?num=10&len=20&digits=on&upperalpha=on&loweralpha=on&unique=on&format=html&rnd=new).
2. Open up your "Starter.cs".</br>&nbsp;\
![Starter Class](https://i.imgur.com/yuV6ieg.png)<br/>
3. Paste in the example just below the plugin author.<br/>
![Paste Example](https://i.imgur.com/rdkDW2V.png)<br/>
5. Build/Complie the plugin and copy the DLL to EzCar.<br/>
![Compiling DLL](https://i.imgur.com/iNy821Z.png)<br/>
6. You will know it works, if the music form has a menu at the top.<br/>
![Menu at the top](https://i.imgur.com/LaKd6yc.png)