# 🔇 Timon is not showing the Wave Animation, Error Code 2012 in the GIF Message #

During the import of Timon somthing broke the Flow responsible for the waving hand animation.

To sovle this issue, open the Power Virtual Agents App in Teams, and open Timon within your Chatbots:
[[/images/KI1.1.jpg]]

Go to the Authoring Canvas of your Greeting topic:
[[/images/KI1.3.jpg]]

[[/images/KI1.4.jpg]]

Delete the WaveGIF Message:
[[/images/KI1.5.jpg]]

Recreate it, by adding a new node:
[[/images/KI1.6.jpg]]
 
[[/images/KI1.7.jpg]]

[[/images/KI1.8.jpg]]

Save the flow:

[[/images/KI1.9.jpg]]

Try again - the issue should be solved now:

[[/images/KI1.10.jpg]]