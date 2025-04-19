UdonPoints has an object structured logging system, allowing developers to integrate their logging system with UdonPoints easily. UdonPoints already supports a native logging system called [ReLog](https://github.com/200Tigersbloxed/ReLog).

## Using ReLog

Simple! First, import the [latest version of ReLog](https://github.com/200Tigersbloxed/ReLog/releases/latest/download/ReLog.unitypackage). Then, simply select your Logger script (should be a child of your UdonPointsManager), then select the CoreLogger you wish to target!

![rhfghjnfgjhn](https://github.com/user-attachments/assets/cbfe9b87-46ee-4c6c-8a4f-8e613c6e5a9c)

> [!NOTE]
> ReLog only supports one CoreLogger, you should not have more than one CoreLogger.

## Developer API

If you are a developer and have your own logging solution, UdonPoints made it very easy to integrate. Simply find the Logger at `Assets/UdonPoints/Logging/Logger.cs` and open it with your preferred editor. You can now add whatever methods you need to log to your solution.

> [!TIP]
>
> Try using [Scripting Definitions](https://docs.unity3d.com/2022.3/Documentation/Manual/PlatformDependentCompilation.html) so users can enable and disable your integration!

### Logger UML

![image](https://github.com/user-attachments/assets/ad95e830-f163-4ab6-bb3e-3308614a9083)

### Example

In this example, I add an object called `specialLogger` with type `MyCustomLogger` and methods similar to the UML above. This is only enabled when the scripting definition `MY_SPECIAL_LOGGER` is present.

```cs
using UdonSharp;
using UnityEngine;

namespace UdonPoints.Logging
{
    [UdonBehaviourSyncMode(BehaviourSyncMode.None)]
    public class Logger : UdonSharpBehaviour
    {
        public UdonPointsManager Manager;

#if MY_SPECIAL_LOGGER
        public MyCustomLogger specialLogger;
#endif
        
        public void Log(string message)
        {
#if MY_SPECIAL_LOGGER
            specialLogger.Log(message);
#endif
            Debug.Log(message);
        }

        public void LogWarn(string message)
        {
#if MY_SPECIAL_LOGGER
            specialLogger.LogWarn(message);
#endif
            Debug.LogWarning(message);
        }

        public void LogError(string message)
        {
#if MY_SPECIAL_LOGGER
            specialLogger.LogError(message);
#endif
            Debug.LogError(message);
        }

        private void Start() => Manager = GetComponent<UdonPointsManager>();
    }
}
```