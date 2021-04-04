# Build



## Requirements

- Java11+
- Gradle



## Import project By Intellij IDEA

1. Clone [PrettyZoo](https://github.com/vran-dev/PrettyZoo) to your local

   ```shell
   git clone https://github.com/vran-dev/PrettyZoo.git
   ```

2. Import by Intellij IDEA

   ```shell
   File -> New -> Project
   ```

   ![project-import-setting](https://raw.githubusercontent.com/wiki/vran-dev/prettyzoo/contributor-guid/img/project-import-setting.png)

3. Enable annotation processor in Intellij IDEA settings

   ```shell
   Build,Execution,Deployment -> Compiler -> Annotation Processors
   ```

   ![annotation-processor-setting](https://raw.githubusercontent.com/wiki/vran-dev/prettyzoo/contributor-guid/img/annotation-processor-setting.png)

4. Change build and run tool to gradle

   ```shell
   Build,Execution,Deployment -> Build Tools -> Gradle
   ```

   ![build-tool-setting](https://raw.githubusercontent.com/wiki/vran-dev/prettyzoo/contributor-guid/img/build-tool-setting.png)



## Running

Use Gradle task application/run to start PrettyZoo

![img](https://raw.githubusercontent.com/wiki/vran-dev/prettyzoo/contributor-guid/img/running.png)

If you prefer command operation, you can use follow command to run

```shell
./gradlew app:run
```



## Package by yourself

You can build  executable software by gradle task

![img/jpackage](https://raw.githubusercontent.com/wiki/vran-dev/prettyzoo/contributor-guid/img/jpackage.png)

or command

```shell
./gradlew app:jpackage
```

- If you are in Windows, The package type is **MSI**

- If you are in OSX, The package type is **dmg**

- If you are in Linux, The package type is **dep** & **rpm**

and packages are placed in directory` {PrettyZoo}/app/build/jpackage`

