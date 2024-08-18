Welcome to the public-mmt wiki!

# Install

Download [latest release](https://github.com/michab66/public-mmt/releases).

# Build

## Preconditions

* [Git](https://git-scm.com/downloads)
* [Coretto JDK 21](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html)
* [Maven 3.9.9](https://maven.apache.org/download.cgi)
* Wix toolset -- Required for Windows Installer

## Configuration

Extend the Maven config at HOME/.m2/settings.xml by adding
```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                          https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <localRepository />
  <interactiveMode />
  <offline />
  <pluginGroups />

  <servers>
    <server>
      <id>github</id>
      <username>peteparker</username>
      <password>ghp_5yp313IJjYB5AqLinvaLidhveYCyeYg313yoI</password>
    </server>
  </servers>

  <mirrors />
  <proxies />
  <profiles />
  <activeProfiles />
</settings>
```