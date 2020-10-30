2020-10-30 10:03:09.794 19835-19835/com.example.covidapp E/AndroidRuntime: FATAL EXCEPTION: main
    Process: com.example.covidapp, PID: 19835
    java.lang.NullPointerException: Attempt to get length of null array
        at java.lang.StringFactory.newStringFromBytes(StringFactory.java:249)
        at com.example.covidapp.service.BluetoothBackgroundService$1.onScanResult(BluetoothBackgroundService.java:87)
        at android.bluetooth.le.BluetoothLeScanner$BleScanCallbackWrapper$1.run(BluetoothLeScanner.java:580)
        at android.os.Handler.handleCallback(Handler.java:883)
        at android.os.Handler.dispatchMessage(Handler.java:100)
        at android.os.Looper.loop(Looper.java:237)
        at android.app.ActivityThread.main(ActivityThread.java:8167)
        at java.lang.reflect.Method.invoke(Native Method)
        at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:496)
        at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1100)
