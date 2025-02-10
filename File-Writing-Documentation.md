## Introduction

In any software project, dealing with files is a common necessity. Whether storing user-generated content, saving logs, or manipulating data files, developers need reliable tools for writing and managing files efficiently. The **file-worker** library simplifies file writing, storing, and appending operations with a well-structured set of utilities.

Imagine you are building a log processing system where you need to store logs efficiently, append new entries, and write structured data into files. This library provides the necessary tools to accomplish these tasks with minimal effort and clear APIs.

## Features Overview

The **file-worker** library offers:
- Easy-to-use methods for writing, storing, and appending file content.
- Support for different encodings and structured data writing.
- File content manipulation with robust and efficient implementations.

## Getting Started

To use this library in your Java project, add the following dependency to your `build.gradle`:

## gradle dependency

Replace the variable ${latestVersion} with the current latest
version: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/io.github.astrapi69/file-worker/badge.svg)](https://maven-badges.herokuapp.com/maven-central/io.github.astrapi69/file-worker)

You can first define the version in the ext section and add than the following gradle dependency to
your project `build.gradle` if you want to import the core functionality of file-worker:

define version in file gradle.properties

```
fileWorkerVersion=${latestVersion}
```

or in build.gradle ext area

```
    fileWorkerVersion = "${latestVersion}"
```

and then add the dependency to the dependencies area

```
    implementation("io.github.astrapi69:file-worker:$fileWorkerVersion")
```

# with new libs.versions.toml file

If you use the new libs.versions.toml file for new automatic catalog versions update

```
[versions]
file-worker-version=${latestVersion}

[libraries]
file-worker = { module = "io.github.astrapi69:file-worker", version.ref = "file-worker-version" }
```
then add the dependency to the dependencies area

```
    implementation libs.file.worker
```

## 📸 Snapshots

[![Snapshot](https://img.shields.io/badge/dynamic/xml?url=https://oss.sonatype.org/service/local/repositories/snapshots/content/io/github/astrapi69/file-worker/maven-metadata.xml&label=snapshot&color=red&query=.//versioning/latest)](https://oss.sonatype.org/content/repositories/snapshots/io/github/astrapi69/file-worker/)

This section describes how to import snapshot versions into your project.
Add the following code snippet to your gradle file in the repositories section:

```
repositories {
   //...
```

```groovy
    maven {
        name "Sonatype Nexus Snapshots"
        url "https://oss.sonatype.org/content/repositories/snapshots"
        mavenContent {
            snapshotsOnly()
        }
    }
```

```
}
```

## Maven dependency

Maven dependency is now on sonatype. Check
out [sonatype repository](https://oss.sonatype.org/index.html#nexus-search;gav~io.github.astrapi69~file-worker~~~)
for latest snapshots and releases.

Add the following maven dependency to your project `pom.xml` if you want to import the core
functionality of file-worker:

    <properties>
            ...
        <!-- FILE-WORKER version -->
        <file-worker.version>${latestVersion}</file-worker.version>
            ...
    </properties>
            ...
        <dependencies>
            ...
            <!-- FILE-WORKER DEPENDENCY -->
            <dependency>
                <groupId>io.github.astrapi69</groupId>
                <artifactId>file-worker</artifactId>
                <version>${file-worker.version}</version>
            </dependency>
            ...
        </dependencies>


---

Now, let’s dive into how you can use this library in your project.

---

## Writing Files with Storable

The `Storable` interface provides a simple and effective way to write data to files. It allows you to store bytes, strings, and collections of strings.

### Example: Writing a String to a File

```java
Storable storable = new Storable() {};
File file = new File("example.txt");
String content = "Hello, World!";

// Write string content to file
storable.toFile(file, content);

System.out.println("File written successfully!");
```

This creates a file `example.txt` and writes `"Hello, World!"` inside it.

### Example: Writing a List of Strings

```java
List<String> lines = List.of("First line", "Second line", "Third line");
storable.toFile(file, lines);

System.out.println("File written with multiple lines!");
```

This writes multiple lines to the file, making it useful for logs or structured text data.

---

## Appending Data with LineAppender

Sometimes, instead of overwriting a file, you may want to append data. `LineAppender` helps you achieve this.

### Example: Appending Lines to a File

```java
File logFile = new File("log.txt");
LineAppender.appendLines(logFile, "New log entry", "Another log entry");

System.out.println("Log entries appended!");
```

This ensures that new lines are added to the existing file content.

---

## Writing and Storing Data with StoreFileExtensions

For developers working with structured files, `StoreFileExtensions` provides utility methods to write content efficiently.

### Example: Writing Data with Encoding

```java
File dataFile = new File("data.txt");
String data = "Sample data with UTF-8 encoding";

StoreFileExtensions.toFile(dataFile, data, "UTF-8");

System.out.println("Data written with encoding!");
```

This ensures that the content is stored with the correct character encoding.

---

## Writing Large Files with WriteFileExtensions

If you need to work with large files, `WriteFileExtensions` provides optimized methods for efficient writing.

### Example: Writing a Byte Array to a File

```java
byte[] binaryData = { 72, 101, 108, 108, 111 }; // "Hello" in ASCII
File binaryFile = new File("binary.dat");

WriteFileExtensions.writeByteArrayToFile(binaryFile, binaryData);

System.out.println("Binary file written successfully!");
```

This ensures that even binary data can be written efficiently.

---

## Unit Testing & Reliability

To ensure reliability, this library includes unit tests that verify functionality.

### Example: Testing File Writing

```java
@Test
public void testToFileWithString() throws IOException {
    File testFile = new File("test.txt");
    String expectedContent = "Test content";
    
    storable.toFile(testFile, expectedContent);
    
    String actualContent = ReadFileExtensions.fromFile(testFile);
    assertEquals(expectedContent, actualContent);
}
```

These unit tests provide confidence that the file operations work as expected.

---

## Conclusion

The **file-worker** library offers a comprehensive set of tools for file writing, storing, and appending. Whether you're building a log system, writing configuration files, or storing structured data, this library provides a simple and efficient API to handle your file operations seamlessly.

Start using it today and take the hassle out of file management in your Java applications!

