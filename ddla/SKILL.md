---
name: ddla
description: DDLA (Domain Driven Design Layered Architecture)， 结合了领域驱动设计思想和六边形架构思想，是DDD实践下的一种分层架构。在需要创建以Java为开发语言的DDD工程架构时使用。
license: MIT
metadata:
  author: lazycece
  version: "1.0.0"
---

让用户给出工程创建的路径，以及groupId、artifactId、version、package等参数，然后在指定路径下执行如下命令完成工程创建：
```bash
mvn archetype:generate \
    -DgroupId=${groupId} \
    -DartifactId=${artifactId} \
    -Dversion=${version} \
    -Dpackage=${package} \
    -DarchetypeArtifactId=ddla-archetype \
    -DarchetypeGroupId=com.lazycece.ddla \
    -DarchetypeVersion=1.0.2
```

执行完成后会在指定路径下创建一个以artifactId命名的文件夹，文件夹内就是创建好的工程架构，用户可以直接在该工程架构上进行开发.

