In order to use the Pl3xMap API in your plugin or addon you must first import it to your project using gradle or maven.

<details>
  <summary>Gradle (Groovy)</summary>

  ```groovy
  repositories {
      maven {
          url = "https://api.modrinth.com/maven"
      }
  }
  dependencies {
      compileOnly "maven.modrinth:pl3xmap:1.19.2-219"
  }
  ```

</details>

<details>
  <summary>Gradle (Kotlin)</summary>

  ```groovy
  repositories {
      maven {
          url = uri("https://api.modrinth.com/maven")
      }
  }
  dependencies {
      compileOnly("maven.modrinth:pl3xmap:1.19.2-219")
  }
  ```

</details>

<details>
  <summary>Maven</summary>

  ```xml
  <repositories>
      <repository>
          <id>Modrinth</id>
          <url>https://api.modrinth.com/maven</url>
      </repository>
  </repositories>
  <dependencies>
      <dependency>
          <groupId>maven.modrinth</groupId>
          <artifactId>pl3xmap</artifactId>
          <version>1.19.2-219</version>
          <scope>provided</scope>
      </dependency>
  </dependencies>
  ```

</details>

### Javadocs

https://billygalbreath.github.io/Pl3xMap/
