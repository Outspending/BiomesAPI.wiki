Getting started with BiomesAPI.

Implementing BiomesAPI and using it within your projects is easy. As shown below these steps are how you add BiomesAPI to your server and use it to its full potential. You can learn about adding the nightly build of BiomesAPI at [Nightly Builds](https://github.com/Outspending/BiomesAPI/wiki/Nightly-Builds).

1. Add `Jitpack` to your repositories

Maven:
```xml
<repositories>
        <repository>
	        <id>jitpack.io</id>
	        <url>https://jitpack.io</url>
	</repository>
</repositories>
```
Gradle:
```groovy
repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}
```
2. Add `BiomesAPI` to your dependancies

Maven:
```xml
<dependency>
	<groupId>com..github.Outspending</groupId>
	<artifactId>BiomesAPI</artifactId>
	<version>VERSION</version>
</dependency>
```
Gradle:
```groovy
dependencies {
	implementation 'com.github.Outspending:BiomesAPI:VERSION'
}
```
3. Reload project
4. Done!

You've successfully added BiomesAPI to your project! Congrats, how easy was that!