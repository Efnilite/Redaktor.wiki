If you want to use Redaktor in a project, you can import it using Maven or Gradle.

## Gradle
If you're using Gradle, it will be pretty easy to import.

**Steps**

#1 - Download the latest jar file (or which version you want) from [here](https://github.com/Efnilite/Redaktor/releases) 

#2 - Create a folder in your project folder (for this example I'll be using `libs`)

#3 - Drag the jar file into the `libs` folder

#4 - Go to your build.gradle file, and add 

```gradle
dependencies {
    compile files("libs/Redaktor.jar")
}
```

## Maven

#1 - Download the latest jar file (or which version you want) from [here](https://github.com/Efnilite/Redaktor/releases) 

#2 - Create a folder in your project folder (for this example I'll be using `libs`)

#3 - Drag the jar file into the `libs` folder

#4 - Go to your pom.xml file, and add 

```maven
<dependency>
    <groupId>com.efnilite</groupId>
    <artifactId>redaktor</artifactId>
    <version>1.0s</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/Redaktor.jar</systemPath>
</dependency>
```