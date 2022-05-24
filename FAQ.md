## I cannot open the app on OSX, it says it is damaged

Apple doesn't like apps which are not going through their App store. To fix this first unzip the application in the `Downloads` folder, then run the following command in a Terminal in your `Downloads` folder is located.

```bash
cd ~/Downloads
sudo xattr -rd com.apple.quarantine OpenSCAD\ Graph\ Editor.app
```

This will remove the quarantine flag from the application and it should now run. You can then drag it to your `Applications` folder.