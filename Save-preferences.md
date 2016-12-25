This library provides an easy wrapper for java properties that can be used to save any setting or string on the users hard disk and find it later again. Each class gets its own property file that is saved in the [applications AppData folder](http://vatbubmvnsites.s3-website-us-west-2.amazonaws.com/common/0.0.21-SNAPSHOT/site/common/apidocs/common/Common.html#getAppDataPath--). Make sure to initialize the library before doing anything else, see the [getting started page](https://github.com/vatbub/common/wiki/Getting-started).

Next, initialize your preferences file by creating a new instance of the `Prefs`-class:
```java
// if you are in a non-static method
Prefs prefs = new Prefs(this.getClass().getName());
// if you are in a static method
Prefs prefs = new Prefs(MyClass.class.getName());
```

Now just use 
```java
prefs.public void setPreference(prefKey, prefValue);
```
and
```java
prefs.getPreference(prefKey, defaultValue);
```
to save and retreive preferences.