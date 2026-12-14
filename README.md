# siri-java-model [![Build](https://github.com/entur/siri-java-model/actions/workflows/push.yml/badge.svg)](https://github.com/entur/siri-java-model/actions/workflows/push.yml) [![Maven Central](https://img.shields.io/maven-central/v/org.entur/siri-java-model)](https://central.sonatype.com/artifact/org.entur/siri-java-model)
```mvn clean install```

Generates Java API based on the xsds for SIRI Versions 
- 1.0
- 1.3
- 1.4
- 2.0

Source 1.0 - 1.4 http://user47094.vs.easily.co.uk/siri/ 

Source 2.0 -> https://www.vdv.de/siri.aspx 

Also provides XML-validation through method `SiriValidator.validate`.

## Releasing

Pushes to `master` only build. To publish a release to Maven Central, open
[Actions > Release to Maven Central](https://github.com/entur/siri-java-model/actions/workflows/release.yml),
click **Run workflow** and choose the increment:

| From `1.2.3-SNAPSHOT` | Releases | Next version |
|---|---|---|
| `patch` (default) | 1.2.3 | 1.2.4-SNAPSHOT |
| `minor` | 1.3.0 | 1.3.1-SNAPSHOT |
| `major` | 2.0.0 | 2.0.1-SNAPSHOT |

The workflow commits both versions to `master` and tags the release. Do not change the version in `pom.xml` by hand.
