# Face AR SDK for Unity Videocall example   
  
The example of Banuba SDK and Agora.io SDK integration to enable augmented reality filters in video calls for Unity.  
  
## Getting Started

1) Get the client token for Banuba SDK. Please fill in our form on banuba.com website, or contact us via info@banuba.com. 
2) Open the project.
3) Download the [Agora Video SDK for Unity v4.5.1](https://download.agora.io/sdk/release/Agora_Unity_RTC_SDK_v4.5.1_FULL.zip), unzip it and import the unitypackage into the project (Assets > Import Package > Custom Package). The latest SDK version is available on the [Agora SDKs download page](https://docs.agora.io/en/sdks?platform=unity). This example is updated for the Agora SDK v4.5.1 API
4) Download and import the [BanubaSDK-import.unitypackage](https://github.com/Banuba/quickstart-unity/releases)
5) Visit agora.io to sign up and get token, app and channel ID.
6) Find the Assets/Resources/BanubaClientToken.txt and paste your client token here.
7) Open the scene VideoCallDemo/demo/MainScene.scene.
8) Find the VideoCanvas object in the scene and set AppID, Token, and your channel name in the properties of the DemoVideoCall script.
9) Run the project in the Editor.
10) For Android/Windows Standalone build you need to add Assets/BanubaFaceAR/BaseAssets/Scenes/LoaderScene and change property 'Scene' of SceneLoader.cs of Canvas entity to 'MainScene'

## Help Resources

 - https://docs.banuba.com/face-ar-sdk-v1/unity/unity_getting_started
 - https://www.agora.io/en/blog/agora-video-sdk-for-unity-quick-start-programming-guide/

## Developer Environment Requirements

Minimum Unity Editor Version: 2019.3.10f1

## License

MIT

