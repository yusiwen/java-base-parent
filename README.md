# Parent POM for Java Projects

[![License](https://img.shields.io/badge/license-Apache%202-4EB1BA.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/yusiwen/java-base-parent/graphs/commit-activity)
[![GitHub tag](https://img.shields.io/github/v/tag/yusiwen/java-base-parent.svg)](https://GitHub.com/yusiwen/java-base-parent/tags/)
[![Maven Central](https://img.shields.io/maven-central/v/cn.yusiwen/java-base-parent)](https://central.sonatype.com/artifact/cn.yusiwen/java-base-parent)
[![CI](https://github.com/yusiwen/java-base-parent/actions/workflows/ci.yml/badge.svg)](https://github.com/yusiwen/java-base-parent/actions/workflows/ci.yml)

Parent POM (Project Object Model) for my Java projects.

## Usage

```xml

<parent>
  <groupId>cn.yusiwen</groupId>
  <artifactId>java-base-parent</artifactId>
  <version>[LATEST_RELEASE]</version>
</parent>

```

## Build behaviour

These settings are inherited by every project, so they are listed explicitly.

- **Test failures fail the build.** Surefire runs its default includes (`Test*`, `*Test`, `*Tests`, `*TestCase`) with no narrowing. To ignore failures in an emergency, pass `-Dmaven.test.failure.ignore=true` on the command line.
- **Coverage is collected, not enforced.** JaCoCo writes `target/coverage-reports/jacoco-unit.exec` and the report, but no `check` goal is bound. Thresholds are project-specific and belong in the project POM or in SonarQube's quality gate.
- **Artifacts carry their commit.** The jar and war manifests record `Git-Revision`, populated at `initialize` by `git-commit-id-maven-plugin`; no `git.properties` file is written. A repository with no commits yet builds with an empty value.
- **Git hooks are installed.** When `.git` exists, the `git-hook` profile installs a conventional-commit `commit-msg` hook and a `post-commit` hook that formats code when a `.format` file is present. Use `-P'!git-hook'` to skip this.
- **PMD is pinned to 3.21.2.** Newer releases bundle PMD 7, while the Alibaba p3c rulesets are built against PMD 6.55.0, so the plugin must not be upgraded.

## Plugins

Code Analysis:

- [Error Prone](https://errorprone.info/index)
- [Modernizer Maven Plugin](https://github.com/gaul/modernizer-maven-plugin)
- [Apache Maven Checkstyle Plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/): Default [checkstyle.xml](https://github.com/yusiwen/maven-build-helper/blob/master/src/main/resources/checkstyle.xml) is injected by [cn.yusiwen:maven-build-helper](https://github.com/yusiwen/maven-build-helper)
- [SpotBugs Maven Plugin](https://spotbugs.github.io/spotbugs-maven-plugin/)
  - [mebigfatguy/fb-contrib](https://github.com/mebigfatguy/fb-contrib)
  - [find-sec-bugs/find-sec-bugs](https://github.com/find-sec-bugs/find-sec-bugs)
  - [KengoTODA/findbugs-slf4j](https://github.com/KengoTODA/findbugs-slf4j)
- [Maven Enforcer Plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)
- [Apache Maven PMD Plugin](https://maven.apache.org/plugins/maven-pmd-plugin/)
- [Alibaba Java Coding Guidelines](https://github.com/alibaba/p3c)
- [SonarQube Scanner for Maven](https://github.com/SonarSource/sonar-scanner-maven)
- [OWASP Dependency Check Plugin](https://jeremylong.github.io/DependencyCheck/dependency-check-maven/): report only, not bound to the build

Code Formatter:

- [Formatter Maven Plugin](https://code.revelc.net/formatter-maven-plugin/): Default indent is 4 spaces, configured by [p3c-formatter-4spaces.xml](https://github.com/yusiwen/maven-build-helper/blob/master/src/main/resources/p3c-formatter-4spaces.xml) (injected by [cn.yusiwen:maven-build-helper](https://github.com/yusiwen/maven-build-helper))
- [ImpSort Maven Plugin](https://code.revelc.net/impsort-maven-plugin/)
- [SortPom Maven Plugin](https://github.com/Ekryd/sortpom)
- [whitespace-maven-plugin](https://github.com/yusiwen/whitespace-maven-plugin)
- [acegi/xml-format-maven-plugin](https://github.com/acegi/xml-format-maven-plugin)

Building:

- [Apache Maven Compiler Plugin](https://maven.apache.org/plugins/maven-compiler-plugin/)
- [Apache Maven Resources Plugin](https://maven.apache.org/plugins/maven-resources-plugin/)
- [Apache Maven Source Plugin](https://maven.apache.org/plugins/maven-source-plugin/)
- [Apache Maven AntRun Plugin](https://maven.apache.org/plugins/maven-antrun-plugin/)
- [fabric8io/docker-maven-plugin](https://github.com/fabric8io/docker-maven-plugin)
- [git-commit-id/git-commit-id-maven-plugin](https://github.com/git-commit-id/git-commit-id-maven-plugin)
- [Git Build Hook Maven Plugin](https://github.com/rudikershaw/git-build-hook)
- [Apache Maven JAR Plugin](https://maven.apache.org/plugins/maven-jar-plugin/)
- [Apache Maven WAR Plugin](https://maven.apache.org/plugins/maven-war-plugin/)
- [Apache Maven Clean Plugin](https://maven.apache.org/plugins/maven-clean-plugin/)
- [Apache Maven Javadoc Plugin](https://maven.apache.org/plugins/maven-javadoc-plugin/)
- [Maven HTMLCompressor Plugin](https://github.com/alextunyk/htmlcompressor-maven-plugin)
- [YUI Compressor Maven Mojo](http://davidb.github.io/yuicompressor-maven-plugin/)

Site and Report:

- [Maven Doxia](https://maven.apache.org/doxia/)
- [Apache Maven Fluido Skin](https://maven.apache.org/skins/maven-fluido-skin/)
- [Apache Maven Changelog Plugin](https://maven.apache.org/plugins/maven-changelog-plugin/)
- [Apache Maven Changes Plugin](https://maven.apache.org/plugins/maven-changes-plugin/index.html)
- [Maven 2 JavaNCSS Plugin](https://www.mojohaus.org/javancss-maven-plugin/)
- [JDepend Maven Plugin](https://www.mojohaus.org/jdepend-maven-plugin/)
- [Maven JXR Plugin](https://maven.apache.org/jxr/maven-jxr-plugin/)
- [Apache Maven Project Info Reports Plugin](https://maven.apache.org/plugins/maven-project-info-reports-plugin/)
- [Taglist Maven Plugin](https://www.mojohaus.org/taglist-maven-plugin/)
- [Versions Maven Plugin](https://www.mojohaus.org/versions-maven-plugin/)

Release and Deploy:

- [Maven Release Plugin](https://maven.apache.org/maven-release/maven-release-plugin/index.html)
- [Apache Maven Deploy Plugin](https://maven.apache.org/plugins/maven-deploy-plugin/)
- [Apache Maven GPG Plugin](https://maven.apache.org/plugins/maven-gpg-plugin/)
- [License Maven Plugin](https://www.mojohaus.org/license-maven-plugin/)
  - [license-maven-plugin-git](https://github.com/mathieucarbou/license-maven-plugin/tree/master/license-maven-plugin-git)
- [Wagon Maven Plugin](https://www.mojohaus.org/wagon-maven-plugin/)
  - [wagon-git](https://mvnrepository.com/artifact/net.trajano.wagon/wagon-git)
  - [Maven Wagon SSH](https://maven.apache.org/wagon/wagon-providers/wagon-ssh/)

Miscellaneous:

- [Animal Sniffer](https://www.mojohaus.org/animal-sniffer/)
- [jdcasey/directory-maven-plugin](https://github.com/jdcasey/directory-maven-plugin)
- [Exec Maven Plugin](https://www.mojohaus.org/exec-maven-plugin/)
- [Apache Maven Dependency Plugin](https://maven.apache.org/plugins/maven-dependency-plugin/)
- [Flyway Maven Plugin](https://flywaydb.org/documentation/usage/maven/)

## Managed dependencies

Only the two annotation artifacts are inherited by a project. Everything else is version-managed: declare the dependency in your own POM to use it.

- [com.github.spotbugs:spotbugs-annotations](https://mvnrepository.com/artifact/com.github.spotbugs/spotbugs-annotations): inherited as `provided` and `optional`, for `@SuppressFBWarnings`
- [org.gaul:modernizer-maven-annotations](https://mvnrepository.com/artifact/org.gaul/modernizer-maven-annotations): inherited as `provided` and `optional`
- [org.projectlombok:lombok](https://mvnrepository.com/artifact/org.projectlombok/lombok): version only; add the dependency (usually `provided`) if the project uses Lombok

## Profiles

- `jar`: Default profile, build jar and skip docker image building
- `docker`: Build jar and docker image
- `release`: Attach sources and javadoc, sign with GPG and publish to Maven Central
- `bundle`: Attach a `base-bundle` assembly
- `compression`: Compress html/css/js files, automatically activated when `.compress` file is found
- `format`: Format all project files, automatically activated when `.format` file is found
- `git-hook`: Install the git hooks, automatically activated when `.git` exists
- `license`: Apply `LICENSE_HEADER` to source files, automatically activated when that file is found
- `jdk8`: Set maven plugins version compatible with JDK8, automatically activated when JDK8 is used
- `error-prone-common`: Import `error_prone_annotations` dependency, automatically activated when `.error-prone` file is found
- `jdk8-error-prone`: Set error prone in JDK8 environment, automatically activated when JDK8 is used
- `jdk9-error-prone`: Set error prone in JDK9+ environment, automatically activated when JDK9+ is used
- `jdk16-error-prone`: Set error prone in JDK16 environment, automatically activated when JDK16+ is used
- `eclipse`: Set m2e configuration, automatically activated when `m2e.version` is set
