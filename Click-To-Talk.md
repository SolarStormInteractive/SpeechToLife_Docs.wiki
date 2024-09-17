Click-to-talk is available in Speech-To-Life 1.0.8 and beyond. If you are targeting a version of Unreal before 5.2, please contact me on Discord and I can send you the necessary patch.

Here is an example blueprint initializing Speech-To-Life in an Actor blueprint. (Note: It is suggested that you setup Speech-To-Life in your pawn or controller class of your player.)

[https://blueprintue.com/blueprint/2w9indhg/](https://blueprintue.com/blueprint/2w9indhg/)

Because Speech-To-Life requires silence to understand when the user has finished talking, it is required that you keep the microphone source running until a Final Result event occurs from Speech-To-Life. If players will be talking for longer periods of time, for example in a ghost game saying something like "Are you here, are you close, are you friendly", you can analyze the current Partial result while the Talk button is down and look for similar phrases in the partial result string.