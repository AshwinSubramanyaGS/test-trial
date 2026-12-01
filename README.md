# Apache Maven Installation Guide
## Ubuntu Linux and Windows 10

**Purpose:** Install and verify Apache Maven on Ubuntu and Windows 10.

**Prerequisites:** Java Development Kit (JDK), terminal access, and an internet connection.

---

## 1. Verify Java Before Installing Maven

Maven is a Java-based build automation tool. A JDK is required to run Maven and compile Java applications.

Maven 3.x requires JDK 8 or later. For modern Java development, JDK 17 or 21 is a practical choice. Check your project's Java version requirements before installing a JDK.

### 1.1 Verify Java on Ubuntu

Open the Ubuntu Terminal and execute:

```bash
java -version
```

Check whether the Java compiler is installed:

```bash
javac -version
```

Check the Java installation path:

```bash
which java
```

**Expected result:** The commands should display the installed Java version and executable location.

If Java is installed and the required JDK is available, proceed to Section 2.

### 1.2 Install Java on Ubuntu if Required

If Java is missing, install the default JDK provided by Ubuntu:

```bash
sudo apt update
sudo apt install default-jdk -y
```

Verify the installation:

```bash
java -version
javac -version
```

If a specific JDK version is required, check which versions are available:

```bash
apt search openjdk
```

For example, to install OpenJDK 21:

```bash
sudo apt install openjdk-21-jdk -y
```

Verify the installation:

```bash
java -version
javac -version
```

### 1.3 Verify Java on Windows 10

Open PowerShell or Command Prompt.

Execute:

```powershell
java -version
```

Then execute:

```powershell
javac -version
```

Check the Java executable location:

```powershell
where.exe java
```

Check the Java home environment variable:

```powershell
$env:JAVA_HOME
```

If Java is installed and the required JDK is available, proceed to Section 3.

### 1.4 Install Java on Windows 10 if Required

The Microsoft Store is not required to install Java. You can use a JDK installer from a trusted vendor.

If you already have a JDK installer, run it and follow the installation instructions.

After installation, reopen PowerShell and verify:

```powershell
java -version
javac -version
```

If these commands are not recognized, configure the Java environment variables as described in Section 4.

---

## 2. Install Maven on Ubuntu Using APT

Ubuntu provides Apache Maven through its APT package repositories.

### Step 1: Update the package list

```bash
sudo apt update
```

### Step 2: Install Maven

```bash
sudo apt install maven -y
```

APT automatically installs the required Maven packages and dependencies.

### Step 3: Verify Maven installation

```bash
mvn -version
```

Expected output will contain information similar to:

```text
Apache Maven 3.x.x
Maven home: /usr/share/maven
Java version: 21.x.x
Java home: /usr/lib/jvm/...
OS name: Linux
```

The exact Maven and Java versions depend on the Ubuntu repositories and installed packages.

### Step 4: Verify the Maven executable

```bash
which mvn
```

Expected output:

```text
/usr/bin/mvn
```

### Step 5: Check the installed Maven package

```bash
apt policy maven
```

This displays the installed version and the available repository version.

**Ubuntu installation completed.** Maven should now be available from any terminal session.

---

## 3. Install Maven on Windows 10

### Is Maven available in the Microsoft Store?

Apache Maven does not provide an official Microsoft Store installation package.

The recommended approach is to install Maven using its official binary ZIP distribution and configure the Windows environment variables.

You can also use a package manager such as Chocolatey or Scoop, but the manual installation below works without requiring another package manager.

### Step 1: Download Maven

Open the official Apache Maven download page:

https://maven.apache.org/download.cgi

Download the latest stable Maven 3.x binary ZIP distribution.

The downloaded file will have a name similar to:

```text
apache-maven-3.x.x-bin.zip
```

Do not download the source archive.

### Step 2: Extract the ZIP file

Extract the downloaded archive to:

```text
C:\Tools
```

After extraction, the directory structure should look similar to:

```text
C:\Tools\
    apache-maven-3.x.x\
        bin\
        boot\
        conf\
        lib\
```

The exact folder name depends on the downloaded Maven version.

### Step 3: Configure the MAVEN_HOME environment variable

1. Open the Windows Start menu.
2. Search for `Edit the system environment variables`.
3. Open the System Properties window.
4. Select the Advanced tab.
5. Click Environment Variables.
6. Under System variables, click New.

Enter the following values:

| Field | Value |
|---|---|
| Variable name | MAVEN_HOME |
| Variable value | C:\Tools\apache-maven-3.x.x |

Replace `3.x.x` with the actual version folder name.

Click OK.

### Step 4: Add Maven to the PATH

In the Environment Variables window:

1. Select the Path variable under System variables.
2. Click Edit.
3. Click New.
4. Add the following entry:

```text
%MAVEN_HOME%\bin
```

5. Click OK on all open windows.

### Step 5: Configure JAVA_HOME if required

Maven requires a valid JDK installation.

If JAVA_HOME is not already configured, add a System variable:

| Field | Value |
|---|---|
| Variable name | JAVA_HOME |
| Variable value | Your JDK installation directory |

For example:

```text
C:\Program Files\Java\jdk-21
```

Use the actual JDK installation path on your computer. Do not include the `bin` directory in JAVA_HOME.

Add the following entry to the Path variable if it is missing:

```text
%JAVA_HOME%\bin
```

### Step 6: Verify the environment variables

Close any existing PowerShell or Command Prompt windows.

Open a new PowerShell window and execute:

```powershell
$env:JAVA_HOME
$env:MAVEN_HOME
```

Check the Java installation:

```powershell
java -version
javac -version
```

Check the Maven installation:

```powershell
mvn -version
```

Expected output will contain information similar to:

```text
Apache Maven 3.x.x
Maven home: C:\Tools\apache-maven-3.x.x
Java version: 21.x.x
Java home: C:\Program Files\Java\jdk-21
OS name: Windows 10
```

If Maven displays its version and Java information, the installation is successful.

---

## 4. Optional: Install Maven on Windows Using Winget

If you prefer a package-manager installation, Windows 10 may support installing Maven through Windows Package Manager.

Open PowerShell and check whether winget is installed:

```powershell
winget --version
```

If it is available, search for Maven:

```powershell
winget search Maven
```

If the search returns an Apache Maven package, install it using the exact package ID displayed in the search results.

For example, if the ID is `Apache.Maven`:

```powershell
winget install --id Apache.Maven -e
```

After installation, close and reopen PowerShell.

Verify:

```powershell
mvn -version
```

If winget does not return a suitable package, use the manual ZIP installation in Section 3.

---

## 5. Test the Maven Installation

After installing Maven, run the following command on either operating system:

```bash
mvn -version
```

This confirms that Maven is installed and can locate Java.

You can also create a simple Maven project to verify that the installation works.

### Step 1: Create a working directory

Ubuntu:

```bash
mkdir maven-demo
cd maven-demo
```

Windows PowerShell:

```powershell
mkdir maven-demo
cd maven-demo
```

### Step 2: Generate a sample Maven project

Run the following command:

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=maven-demo -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
```

Maven will download the required dependencies and generate a Java project.

### Step 3: Build the project

```bash
cd maven-demo
mvn package
```

If the build succeeds, Maven will create a `target` directory containing the compiled application and packaged JAR file.

---

## 6. Troubleshooting

### Error: `mvn is not recognized`

**Windows:** Maven's `bin` directory may not be configured in PATH. Verify the MAVEN_HOME variable and the Path entry, then reopen PowerShell.

**Ubuntu:** Verify that Maven is installed:

```bash
sudo apt install maven
```

### Error: `JAVA_HOME is not defined correctly`

Ensure JAVA_HOME points to the JDK installation directory, not its `bin` folder.

For example:

```text
C:\Program Files\Java\jdk-21
```

### Error: `java is not recognized`

Verify that the JDK is installed and that its `bin` directory is included in PATH.

On Windows, reopen the terminal after changing environment variables.

### Maven is using the wrong Java version

Run:

```bash
mvn -version
```

Maven displays the Java version it is actually using.

If the version is incorrect, check JAVA_HOME and PATH, and ensure

4.3 Create the Maven Project Structure

Create the following folders and files:

devops-day1/
│
├── pom.xml
├── Jenkinsfile
├── README.md
│
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── sait/
    │               └── Calculator.java
    │
    └── test/
        └── java/
            └── com/
                └── sait/
                    └── CalculatorTest.java

4.4 Create pom.xml

Add the following configuration:

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.sait</groupId>
    <artifactId>devops-day2</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.10.2</junit.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>

        </plugins>
    </build>

</project>

Explain only the important elements:

Element

Purpose

groupId

Identifies the project organization

artifactId

Identifies the project

version

Identifies the application version

dependencies

Defines external libraries

compiler plugin

Compiles Java source code

Surefire plugin

Executes unit tests

The project targets Java 17 bytecode and requires a compatible JDK.

4.5 Create Calculator.java

Location:

src/main/java/com/sait/Calculator.java

package com.sait;

public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

}

Explain that this is the application source code.

4.6 Create CalculatorTest.java

Location:

src/test/java/com/sait/CalculatorTest.java

package com.sait;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class CalculatorTest {

    @Test
    public void testAddition() {

        Calculator calculator = new Calculator();

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }

    @Test
    public void testSubtraction() {

        Calculator calculator = new Calculator();

        int result = calculator.subtract(20, 10);

        assertEquals(10, result);
    }

}

Explain:

@Test identifies a test method.

assertEquals() compares expected and actual results.

JUnit executes the tests.

4.7 Execute Maven Commands

Open the VS Code integrated terminal.

Verify Java:

java -version

Verify Maven:

mvn -version

Compile:

mvn compile

Execute tests:

mvn test

Package:

mvn package

Expected output:

BUILD SUCCESS

