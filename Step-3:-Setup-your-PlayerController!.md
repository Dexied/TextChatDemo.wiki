Open your PlayerController blueprint. In my case i will open my BP_DemoPlayerController from this Demo project!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/dee86d09-7596-4eb8-9295-6f277a082f17)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

Click "Add" and add TextChat component to your PlayerController:

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/d203de2a-dd13-4ae2-9b9c-a40e8c1be48b)
![image](https://github.com/Dexied/TextChatDemo/assets/33525453/095e69c6-9ee4-4bb8-9cee-55652b5e86d3)


![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

On right side in "Details" panel you can setup command prefix:

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/d3213947-22c7-461b-9c9a-520f5978c1b2)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

Then you must add "TextChatInterface" to your PlayerController. To make it - click ClassSettings:

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/380c9a7c-ff83-4609-817e-454bf3c46848)

Now on the right side of the "Details" panel, click Add and add the "TextChatInterface" interface

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/b50efee4-9919-43f6-b216-0b1d14a46599)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

On the left side of the "Interfaces" panel, you'll see the features you'll need to fill in! 

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/49edd68a-43fc-4189-b5cd-3c3acfc094e7)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

HasPrivateMessageAccess - specify whether the player has access to private messages from another user!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/8913aaaa-26c1-4f64-8db9-e26c07e62114)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

HasChannelWriteAccess - specify if a player can write in the chat channel!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/5582f941-6335-4aa0-acfd-18f4de8ef098)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

HasChannelMessageAccess - specify whether the player can read messages in the channel. In the example, I have shown how to make a player receive messages in the Team channel only from players who are in the same team!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/ecd4cb3f-8530-418d-b858-42c6d55118d5)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

GetTextChatComponent - specify here the TextChatComponent we added earlier!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/e8f91f28-69a3-45bc-9536-754d5df4106c)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

ExecuteTextChatCommandInPrivate - is called locally if the player has entered a command in private chat. If ReturnValue is set to False, the message will be sent to the other user, so if you want to ensure that after your command has been executed and the other user does not receive the message (e.g. "/clear"), then specify True in ReturnValue!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/35b96915-4d78-469e-9b1a-f3a3abb89871)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)

ExecuteTextChatCommandInChannel - Also called locally, works the same as the previous function, only for channels! In the example below, I show how to make a "clear" command that will clear the chat in the current channel locally!

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/f11f7c43-ce39-4a31-9edb-4517e6d32e81)

![image](https://github.com/Dexied/TextChatDemo/assets/33525453/caa0a4a1-5b80-473e-a4fa-c7f121ad2b7d)

![line](https://github.com/Dexied/TextChatDemo/assets/33525453/d0f79705-c2dc-484d-90d5-fde884c43d1d)
