You need to upload this file in binaries section of github releases. The format has been specially designed to have greater control over different builds for particular devices.

Let me first put an example `update.json` file and then i will explain each line in detail.
> Format of update.json is subject to change whenever new features will be added. This will not break your previous releases as parsing of json happens inside applicaton itself. For new projects/releases, make sure you visit this page again.

```json
{
  "builds" : [
    {
      "arch": ["armeabi-v7a", "arm64-v8a", "x86", "x86_64"],
      "min_api": 21,
      "api" : 30,
      "artifact" : "appupdater-1.0-armeabi-v7a-debug.apk"
    }]
}
```

### builds
You can have multiple apk files for different android versions and 32-bit or 64-bit. To control which file need to be downloaded from releases section, you need to set up a list of builds (even if you have only one). Module will select the first build which matches all the criteria for device, remaining all will be ignored. So, you need to order your builds from more specific to more general. You can experiment independently as it doesn't require any new commit, just go to releases anytime and replace your `update.json` file and change is implemented instantly.

List of builds contains information about each build in form of dictionary. Lets go one step deeper to explore.
#### arch
This is list of ABIs that your application supports. It is used to 32-bit and 64-bit compatibility. Your 64-bit build should appear prior to 32-bit build in list of builds. Kivy supports four ABIs, those mentioned in json. You can also see `buildozer.spec` file to know or change it.
#### min_api (optional)
This is minimum sdk version that your build will support. To know SDK version of particular android version, [visit here](https://developer.android.com/reference/android/os/Build.VERSION_CODES).

Although optional, i would recommend to give it some value as API issues may arise with older android versions. Practically, this should corresponds to min_api of buildozer.spec file.

#### api (optional)
This is highest sdk version your build will support. Generally, this is very specific and you can leave it empty without much worries but important if you want to create different APKs for different android version ranges.

#### artifact
File name available in latest release to be downloaded for particular build. This file will be downloaded if all the conditions of particular build matches with device. Make sure that file installs properly otherwise user may get trapped into updating loop.