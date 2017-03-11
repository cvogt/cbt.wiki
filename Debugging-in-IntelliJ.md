You can debug your CBT builds and CBT itself in IntelliJ.

In order to do that add cbt as well as your project's build directories as two modules to your IntelliJ project:

![image](https://cloud.githubusercontent.com/assets/274947/23827388/d5fecda2-0680-11e7-90c6-056155447038.png)

Make your build module depend on the cbt module.

Inside the modules mark the directories with scala/java files as source directories. For cbt itself that's `compatibility/`, `nailgun_launcher/`, `stage1/`, `stage2/` and as needed anything under `libraries/` or `plugins/`.

![image](https://cloud.githubusercontent.com/assets/274947/23827419/3f33f61c-0681-11e7-8425-dc1174c8a318.png)

Mark the target directories inside of them as excluded.

![image](https://cloud.githubusercontent.com/assets/274947/23827434/5feea53c-0681-11e7-8418-32be12a4776c.png)


Start a CBT task in debug mode

![image](https://cloud.githubusercontent.com/assets/274947/23827441/803f2e74-0681-11e7-9e0a-718857dc5423.png)

Create a remote debug configuration in IntelliJ

![image](https://cloud.githubusercontent.com/assets/274947/23827443/8be38400-0681-11e7-871b-541bcee0bc5f.png)

![image](https://cloud.githubusercontent.com/assets/274947/23827448/a7ff17b2-0681-11e7-9330-4ee41d81a1df.png)

Give it a name

![image](https://cloud.githubusercontent.com/assets/274947/23827449/b87c8958-0681-11e7-963b-0371ad600488.png)

The settings should all be fine. Just click OK.

![image](https://cloud.githubusercontent.com/assets/274947/23827451/c6fde6de-0681-11e7-89e3-894906379a5a.png)


Click the debug icon

![image](https://cloud.githubusercontent.com/assets/274947/23827453/d6963790-0681-11e7-8019-560e57abce6f.png)


If you set a break point in a file CBT has to go through (and marked the file's directory as a source directory) you should stop at the break point. You can also simply hit pause and see where CBT is right now.

![image](https://cloud.githubusercontent.com/assets/274947/23827468/13907660-0682-11e7-853d-f8677f539803.png)
