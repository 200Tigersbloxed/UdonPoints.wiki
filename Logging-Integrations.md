UdonPoints has an object structured logging system, allowing developers to integrate their logging system with UdonPoints easily. UdonPoints already supports a native logging system called [CHAMCHI_Console](https://github.com/kibalab/CHAMCHI_Console).

## Using CHAMCHI_Console

Firstly, import the CHAMCHI unitypackage into your project. Then follow their setup for creating a DebugUI.

Once completed, it's time to enable the integration! Simply head over to your manager and you should see the Chamchi Logger Integration section appear. Click `Enable Chamchi Integration` and your solution should recompile.

> [!NOTE]
>
> If you do not see the Chamchi Logger Integration section, that means Chamchi was not found. Please make sure the following directories are valid:
> + `Assets/Chamchi`

![bdhfgbhjgdf](https://github.com/user-attachments/assets/29dbd323-7f9c-4e80-816c-abdeb5bbb3fa)

Now, you need to setup your logger for Chamchi. Simply click `Edit Current Logger` and add your DebugUI to the `Log Panels` section.

![hjbdfhjdgf](https://github.com/user-attachments/assets/30729b6f-5baa-4d0f-a17e-3d4c831e2913)

And that's it! You should now see logs appear in Chamchi.

> [!IMPORTANT]
>
> Please do not report issues with Chamchi to UdonPoints!

If you ever want to disable Chamchi integration, simply go to your manager and click `Disable Chamchi Integration`.

> [!WARNING]
>
> Do not delete any files before disabling the integration!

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

#if UDONPOINTS_CHAMCHI
        public LogPanel[] LogPanels;
#endif

#if MY_SPECIAL_LOGGER
        public MyCustomLogger specialLogger;
#endif
        
        public void Log(string message)
        {
#if UDONPOINTS_CHAMCHI
            foreach (LogPanel logPanel in LogPanels)
            {
                logPanel.Log(Manager, message);
            }
#endif
#if MY_SPECIAL_LOGGER
            specialLogger.Log(message);
#endif
            Debug.Log(message);
        }

        public void LogWarn(string message)
        {
#if UDONPOINTS_CHAMCHI
            foreach (LogPanel logPanel in LogPanels)
            {
                logPanel.LogWarn(Manager, message);
            }
#endif
#if MY_SPECIAL_LOGGER
            specialLogger.LogWarn(message);
#endif
            Debug.LogWarning(message);
        }

        public void LogError(string message)
        {
#if UDONPOINTS_CHAMCHI
            foreach (LogPanel logPanel in LogPanels)
            {
                logPanel.LogError(Manager, message);
            }
#endif
#if MY_SPECIAL_LOGGER
            specialLogger.LogError(message);
#endif
            Debug.LogError(message);
        }

        private void Start() => Manager = GetComponent<UdonPointsManager>();
    }
}
```