Offline mode is basically a frontend only version of *rpv-web*. It does not require the *rpv-web* executable and can run on any operating system. A publicly accessible instance is accessible through a [GitHub Pages deployment](https://qtc-de.github.io/rpv-web/) of this repository.

![image](https://github.com/qtc-de/rpv-web/assets/49147108/318da0a4-a716-46bb-908a-a57f9b8da909)

Obviously, when running in *offline mode*, *rpv-web* cannot display any *live RPC* data. However, it still can process *snapshot* data that was previously captured using the *rpv-web* executable. This allows for easy comparison and sharing of *RPC* data from other systems. *rpv-web* in *offline mode* works truly offline. It is a single page deployment that does not send any data to the application server.

![image](https://github.com/qtc-de/rpv-web/assets/49147108/c146589d-c8f1-43a5-bf5a-7eae8d93710f)

Snapshots also create the decompiled *RPC* interface information. Therefore, you can use the decompile context menu within the *rpv-web* offline version as usual:

![image](https://github.com/qtc-de/rpv-web/assets/49147108/5ece036c-9681-40bf-96d7-23dfd51ccc15)