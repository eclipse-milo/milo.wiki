<a id="getting-started"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

This page sets up the Maven project that the two tutorials share and shows how to compile and launch programs from it. Once the project builds, the tutorials only ask you to save a Java file and run it.

## What you need

Use Java 17 or later and Maven 3.6.3 or later. Your application can embed the client SDK, the server SDK, or both. This guide's examples were built and run with Temurin 17.0.19+10 and Maven 3.9.16.

Version 1.2.0-SNAPSHOT is unreleased. The latest release on 2026-10-04 is [1.1.7](https://github.com/eclipse-milo/milo/tree/v1.1.7), so for 1.1 APIs, use that release's source and examples. This guide's examples use 1.2 APIs, except the blocks labeled "Before" in the [migration guide](Release-Notes-1.2.0), which use 1.1.7.

<a id="dependencies"></a>

## Create the project

Create an empty Maven application directory and save this complete configuration as `pom.xml`. It includes both SDKs so the two tutorials can share one project. A client-only application can omit `milo-sdk-server`, and a server-only application can omit `milo-sdk-client`.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>example</groupId>
  <artifactId>milo-first-programs</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <repositories>
    <repository>
      <id>sonatype-snapshots</id>
      <url>https://central.sonatype.com/repository/maven-snapshots/</url>
      <releases><enabled>false</enabled></releases>
      <snapshots><enabled>true</enabled></snapshots>
    </repository>
  </repositories>
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.eclipse.milo</groupId>
        <artifactId>milo-bom</artifactId>
        <version>1.2.0-SNAPSHOT</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.eclipse.milo</groupId>
      <artifactId>milo-sdk-client</artifactId>
    </dependency>
    <dependency>
      <groupId>org.eclipse.milo</groupId>
      <artifactId>milo-sdk-server</artifactId>
    </dependency>
    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-simple</artifactId>
      <version>2.0.18</version>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.15.0</version>
      </plugin>
    </plugins>
  </build>
</project>
```

The imported BOM aligns the versions of all Milo artifacts, which is why the SDK dependencies carry no version of their own. Without a BOM, give each SDK dependency the same explicit Milo version.

The SLF4J Simple dependency supplies console logging for the tutorials. In an existing application, use its logging provider instead. The compiler plugin's Java release setting controls compilation, but it does not install a JDK.

<a id="snapshot-repository"></a>

## Where the snapshot comes from

The POM's `sonatype-snapshots` repository resolves the preview artifacts from `central.sonatype.com/repository/maven-snapshots/`, and releases resolve through Maven Central. The source README at this baseline still lists `oss.sonatype.org` and older release coordinates. For 1.2.0-SNAPSHOT, this tutorial's POM supersedes those entries.

A snapshot label names a moving target. The source commit above identifies the API baseline, but a later download with the same `1.2.0-SNAPSHOT` label can contain changes. When this guide was written, a fresh consumer project resolved snapshot timestamp `20261004.170950`. A timestamped repository artifact and a Git commit are separate identifiers, so do not assume they are byte-for-byte identical.

To reproduce a build, keep the resolved artifact versions and JAR hashes with the build record. To develop against this exact source commit, follow the [source build instructions](Contributing) and build that revision.

Maven can select a newer remote snapshot after you install a local build. It can also select a newer local installation when you intended to use the published snapshot. Take these steps to use your source build consistently.

- Install it in a dedicated local repository.
- Remove this POM's snapshot repository for that consumer.
- Check that no settings profile or mirror reintroduces a snapshot source.
- Confirm resolution with the classpath file produced below, plus the `maven-metadata-local.xml` and repository metadata in the artifact directories.

<a id="run-an-example"></a>

## Compile and run the tutorial programs

The tutorials give you two programs, [FirstServer](First-Server) and [FirstClient](First-Client), each with the path to save it under. After you save them, compile from the application directory and write the runtime dependency classpath.

```sh
mvn -q compile org.apache.maven.plugins:maven-dependency-plugin:3.9.0:build-classpath -Dmdep.outputFile=target/classpath.txt
```

Successful compilation creates `target/classes`, and the dependency goal writes `target/classpath.txt`. Each tutorial's launch command puts both on the classpath. Start the server in one terminal and the client in another, and the client prints `Temperature: 21.5`. The two programs run as separate processes so that each one's ownership and shutdown stay visible, and both have explicit shutdown paths.

The shell launch commands use the POSIX classpath separator `:`. On Windows, use the IDE entry points, or change the separator to `;` and read the classpath file with your shell.

## When things go wrong

| Symptom | What to check |
| --- | --- |
| Maven cannot resolve a snapshot | Check that the repository is reachable and that snapshots are enabled. |
| Java reports an unsupported class version | Check the runtime that the launching shell selects, not only the compiler. |
| The client reports `Bad_ConnectionRejected` | Start FirstServer, or check whether it failed to bind. See [Troubleshooting](Troubleshooting). |

## Larger examples

The [Wiki examples module](https://github.com/eclipse-milo/milo/blob/9530339a1043545b78dbe4dbc45e7961f205792f/milo-examples/wiki-examples/README.md) contains the complete tutorial programs. For larger programs, [Examples](Examples) describes the source examples, their learning paths, and the network precautions their shared ExampleServer needs, because it binds all interfaces and exposes an unsecured anonymous endpoint.

## Next steps

Continue with [OPC UA concepts](OPC-UA-Concepts), which explains the Nodes, references, and services the tutorials use. If you already know OPC UA, go straight to [Your first server](First-Server).

Related: [Your first client](First-Client) · [Examples](Examples) · [Client SDK](Client) · [Server SDK](Server) · [Contributing](Contributing)
