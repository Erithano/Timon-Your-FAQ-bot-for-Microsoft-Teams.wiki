# 🔇 Timon is not showing the Wave Animation or feedback/questions to internal experts not working - Error Code 2012 in the GIF Message #

During the import of Timon something broke the Flow responsible for the waving hand animation and/or feedback or questions to internal experts.

Don't worry - it's an easy fix!

The solution is to open the topic, delete and recreate the last step, then save the topic and **Publish**.

Below screenshots show how to fix the flow for the Wave Gif, but **the approach is the same for any of Timon's three (3) included flows**

Open the Power Virtual Agents App in Teams, and open Timon within your Chatbots:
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

_PS. Kudos to user "gavinjhunter" for suggesting an update in this in Known Issues 👍_