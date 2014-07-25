# FAQ

* **I get error: "sed: can't read fingerterm.pro: No such file or directory"**

Projects -> Build & Run in Qt Creator and deselect "Shadow build" for both Build Settings.

This is most likely because fingerterm doesn't use .yaml file and instead have hand-written specfile.

* **When trying to Run I get error message saying `/opt/sdk` doesn't exist.**

Create that directory on your device and give chmod it to nemo:nemo.