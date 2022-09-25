# JavaKube Framework

The JavaKube Framework is a Java library that aims to simplify development of Java applications deployed in a Kubernetes environment. To do so it provides a rich set of capabilities build on top the standard Kubernetes Java client such as:

- spinning up a local Kubernetes instances (using MiniKube);

- deploying and managing third party application using either local Kubernetes cluster (managed by the framework) or a remove Kubernetes cluster;

- a rich library of well-known applications deployable though the framework with standard configuration and standard set of application-agnostic operators;

- test framework based on JUnit 5 for testing of deployment configuration of Helm-based projects.

To achieve these goals the JavaKube framework fits in the Kubernetes ecosystem as demonstrated by the following diagram: 

![architecture](https://user-images.githubusercontent.com/2796966/192165372-f1c52b82-20f5-4166-ad39-31a5b6554797.png)
