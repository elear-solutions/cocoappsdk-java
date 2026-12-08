# COCO App SDK for Java and Android

Coordinates, all at the same version:

- buzz.getcoco:cococlientsdk-java
- buzz.getcoco:cocomediasdk-java
- buzz.getcoco:cococlientsdk-android
- buzz.getcoco:cocomediasdk-android

cococlientsdk-android depends on cococlientsdk-java. cocomediasdk-android depends on cocomediasdk-java.

Registry: https://maven.pkg.github.com/elear-solutions/cocoappsdk-java

Create your own classic personal access token with the read:packages scope and use it for local builds and CI. A public package on GitHub Packages still requires that token.

Gradle:

    repositories {
        maven {
            url = uri("https://maven.pkg.github.com/elear-solutions/cocoappsdk-java")
            credentials {
                username = System.getenv("GITHUB_ACTOR")
                password = System.getenv("GITHUB_TOKEN")
            }
        }
    }

For Maven, set a server in settings.xml whose id matches that repository. The username is your GitHub login and the password is the token.

Verify the published signatures with this public key:

    <paste the ASCII public key of the existing coco signing secret>
