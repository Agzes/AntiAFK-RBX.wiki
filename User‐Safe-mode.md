[<- Back to Wiki](https://github.com/Agzes/AntiAFK-RBX/wiki/)

<h1 align="center"> AntiAFK-RBX | Wiki > User-Safe mode | 20.03.25 </h1>

### The **"User-Safe"** function allows you to conveniently use your PC while AntiAFK is enabled. 
> When the feature is enabled, before taking an anti-AFK action, it will check if you are using your keyboard (typing) or mouse (button only) for 3 seconds. If you are using either, it will wait until you stop using them. However, after 60 seconds and 1 notification, an anti-AFK action will occur to avoid being kicked from the server.

```mermaid
graph LR

A(⚙️ AntiAFK-RBX) -- with User-Safe --> US(User-Safe) --> E(Checks for Input from user for 3 seconds ) --> N(User Typing or Clicking) -- Send Notify --> E
A -- without User-Safe --> AC(🚀 AntiAFK-Action)
US --> W(Wait for 60 seconds)
W --> AC
E --> Y(User AwayFromKeyboard)
Y --> AC

```