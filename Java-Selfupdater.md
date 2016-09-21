This artifact can enable your app to update itself. Follow this article to see how.
# Prerequisites
The only (but very challenging) prerequisite is that you publish your app to a public Maven Repository. If you don't know what Maven is, visit [this article](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).

If you don't have your own public maven repository, you might want to have a look at [Bintray](https://bintray.com/) or [Jitpack](https://jitpack.io/). They are both free hosters for maven repos as long as your project is open source.

# Adding version info to your MANIFEST.MF
You will need to command maven to put the versioning info into the MANIFEST.MF of your jar file. To do so, you need to configure the `maven-assembly-plugin` as follows:
```xml
<build>
    ...
    <plugins>
        ...
        <plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                        <configuration>
                            <archive>
                                <manifest>
                                    <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
                                    <addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>
                                </manifest>
                                <manifestEntries>
                                    <Implementation-Build>${buildNumber}</Implementation-Build>
                                    <Custom-Implementation-Build>${buildNumber}</Custom-Implementation-Build>
                                </manifestEntries>
                            </archive>
                            ...
                        </configuration>
                    </execution>
                </executions>
            </plugin>
    ...
    </plugins>
</build>
```

# Preparing the app config
You need to tell the UpdateChecker the `groupId`, `artifactId` and `packaging` of your app and the base url of your maven repository. If you use bintray, this would be _http://dl.bintray.com/<yourUsername>/<yourRepoName>_
If you use a custom classifier (e. g. _"jar-with-dependencies"_), you need to specify that too.
The `groupId` and `artifactId` are obviously entirely chosen by you, the packaging is usually `jar` if you did not specify anything else in your _POM_.

You can choose any way to save this info in your app but we suggest a Config class which might look like that:

```java
public class Config{
    public static final String groupId = "myGroupId";
    public static final String artifactId = "myFancyArtifact";
    public static final String packaging = "jar";
    public static final String classifier = "jar-with-dependencies";
    public static final URL getMavenBaseURL(){
        URL res = null;
	try {
	    res = new URL("http://dl.bintray.com/vatbub/fokprojectsSnapshots");
        } catch (MalformedURLException e) {
	    log.getLogger().log(Level.SEVERE, "An error occurred", e);
	}

	return res;
    }
}
```

# The two ways to check for updates
There are two modes of update checking. One, where the user may ignore an update and the other where that setting is overridden. An example:
* The user runs v0.0.1
* You call the UpdateChecker at the beginning of you `main`-method.
* Version 0.0.2 is published
* The user is prompted to update to v0.0.2 but currently has no time to do the update, so he clicks the _ignore_ button.
* Now, the user will not be prompted anymore at application startup to upgrade to that particular version.
* If you publish another update (let's say v0.0.3), the user will be prompted again, as he only ignored the update to v0.0.2
* Anyway, you might want to place a button in your app that is called _Check for updates_.
* If the user clicks that button, the `UpdateChecker` will be called in the second mode and the user will be prompted for an update even if he ignored it.

# The actual call to check for updates
You usually want to call the `UpdateChecker` in a secondary thread to prevent your gui from freezing while update info is downloaded from your repo.

## Mode 1 (ignored updates are really ignored)
Just call `isUpdateAvailable(repoBaseURL, mavenGroupID, mavenArtifactID, mavenClassifier)` and place your config from earlier on in there. The resulting `UpdateInfo`-object will tell you everything about the current state:
* `UpdateInfo.mavenRepoBaseURL`: The repo url you specified
* `UpdateInfo.mavenGroupID`: The groupId you specified
* `UpdateInfo.mavenArtifactId`: The artifactId you specified
* `UpdateInfo.mavenClassifier`: The classifier you specified
* `UpdateInfo.packaging`: The packaging you specified or `"jar"` if you didn't specify anything
* **`UpdateInfo.showAlert`: Tells you if you should display an update prompt to the user**
* `UpdateInfo.toVersion`: The version of the app installed after updating
* `UpdateInfo.fileSizeInMB`: The file size of teh update in Megabytes.

**Note:** If you have a packaging that differs from _jar_ you need to call `isUpdateAvailable(repoBaseURL, mavenGroupID, mavenArtifactID, mavenClassifier, packaging)`

### If the user decides to ignore an update...
... you call `UpdateChecker.ignoreUpdate(versionToIgnore)` and specify `UpdateInfo.toVersion` as the version to be ignored. This tells the library to ignore that particular version in the future.

## Mode 2 (Ignore-setting is overridden)
The procedure is the very same as for mode 1, except that you call `UpdateChecker.isUpdateAvailableCompareAppVersion(...)` instead.

# Download an update

If the user decides to apply an update he was prompted for, you just call `UpdateChecker.downloadAndInstallUpdate(updateToInstall)` with `updateToInstall` beeing just that `UpdateInfo`-object you get when calling `isUpdateAvailable(...)` or `isUpdateAvailableCompareAppVersion(...)`. 

## Add a progress gui and additional download options
While the above call is the simplest one, the user gets stuck with no information about the download- and installation progress. This might be bad especially when the user has a slow internet connection or errors occur. This is why you might want to include a progress gui. To do so, you have two options:
1. If you wish to have a completely customized gui and full control over the download options: Create any gui-class that implements the `UpdateProgressDialog`-interface and call `UpdateChecker.downloadAndInstallUpdate(updateToInstall, guiInstance)`
2. If you are lazy, you can use the predefined gui for that. In that case just call `new UpdateAvailableDialog(updateToInstall)`

Beware that the second option handles the entire user interaction so your code should look similar to that (of you use the 2nd option):

```java
Thread updateThread = new Thread() {
    @Override
    public void run() {
        UpdateInfo update = UpdateChecker.isUpdateAvailable(...);
        if (update.showAlert) {
            Platform.runLater(new Runnable() {
                @Override
                public void run() {
                    new UpdateAvailableDialog(update);
                }
            });
        }
    }
};
updateThread.start();
```

If you use the secont option, all of the following options will be automatically set to their default values. If you still wish to customize them, you will need to subclass `UpdateAvailableDialog` and make your changes there.

If you use option one, you are free to change the following options. Just add them to your call of `downloadAndInstallUpdate(...)`:
* `UpdateProgressDialog guiInstance`: The instance of your custom gui where the update progress should be shown.
* `boolean launchUpdateAfterInstall`: If `true`, the updated app version will be automatically launched after the download. (Default value: `true`)
* `boolean deleteOldVersion`: If `true`, the old app version will be deleted after the update finishes.

**Notes concerning deleteOldVersion:** 
* This option only deletes your main app file (e. g. the old jar file). Any other files created by your app (preferences, ...) will not be touched by this.
* Due to a limitation of Windows, the app can't actually delete itself (due to file locking). This is why we implemented a workaround that unfortunately needs further action on your side:
If the option is set to true, the updated app version will be launched with an additional startup parameter _"deleteFile=PathToOldJar"_. The only thing you need to do is to call `UpdateChecker.completeUpdate(String[] startupArgs)` in your `main`-method and it will do the rest.

# Final Code
If you did everything correctly, your code could look like this:

```java
public class Config{
    public static final String groupId = "myGroupId";
    public static final String artifactId = "myFancyArtifact";
    public static final String packaging = "jar";
    public static final String classifier = "jar-with-dependencies";
    public static final URL getMavenBaseURL(){
        URL res = null;
	try {
	    res = new URL("http://dl.bintray.com/vatbub/fokprojectsSnapshots");
        } catch (MalformedURLException e) {
	    log.getLogger().log(Level.SEVERE, "An error occurred", e);
	}

	return res;
    }
}

// File MainClass.java

import common.UpdateChecker;

public class MainClass(){
    public static void main(String[] args){
        // Complete previous updates
        UpdateChecker.completeUpdate(args);

        // Check for new updates
        Thread updateThread = new Thread() {
            @Override
            public void run() {
                UpdateInfo update = UpdateChecker.isUpdateAvailable(...);
                if (update.showAlert) {
                    Platform.runLater(new Runnable() {
                        @Override
                        public void run() {
                            new UpdateAvailableDialog(update);
                        }
                    });
                }
            }
        };
        updateThread.start();

        // Do your stuff
    }

    public void checkForUpdatesButtonHandler(){
        // Check for new version ignoring ignored updates
        Thread updateThread = new Thread() {
            @Override
            public void run() {
                UpdateInfo update = UpdateChecker.isUpdateAvailableCompareAppVersion(...);
                Platform.runLater(new Runnable() {
                    @Override
                    public void run() {
                        new UpdateAvailableDialog(update);
                    }
                });
            }
        };
        updateThread.start();
    }
}
```