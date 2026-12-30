---

title: "Supported Versions and Compatibility"
description: "Details on KubeRocketCI's support for its three most recent versions, including a release schedule, lifecycle, and compatibility with EKS and OpenShift versions."
sidebar_label: "Supported Versions"

---
<!-- markdownlint-disable MD025 -->

# Supported Versions and Compatibility

<head>
  <link rel="canonical" href="https://docs.kuberocketci.io/docs/supported-versions" />
</head>

At the KubeRocketCI, our commitment to providing a robust and reliable service involves supporting the latest innovations while ensuring stability and security. To maintain this balance, we focus our active **support on our platform's three most** recent versions.
This approach allows us to dedicate our resources to delivering cutting-edge features, enhancing performance, and fortifying security measures while ensuring a consistent and optimized user experience across the platform.

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Release Schedule and Lifecycle

    section (Under Development)
    KubeRocketCI 3.18 SNAPSHOT: crit, r48, 2026-12-17, 2027-04-17

    section (Supported)
    KubeRocketCI 3.17 Release: active, r47, 2026-12-17, 2027-04-17

    section (Supported)
    KubeRocketCI 3.16 Release: active, r46, 2026-10-20, 2027-04-17

    section (Supported)
    KubeRocketCI 3.15 Release: active, r45, 2026-08-10, 2027-04-17

    section (Unsupported)
    KubeRocketCI 3.14 Release: active, r44, 2026-07-14, 2026-12-17

    section (Unsupported)
    KubeRocketCI 3.13 Release: active, r43, 2026-03-27, 2026-10-20

    section (Unsupported)
    KubeRocketCI 3.12 Release: active, r42, 2025-07-22, 2026-08-10

    section (Unsupported)
    KubeRocketCI 3.11 Release: active, r41, 2025-03-21, 2026-07-14

```

By concentrating our support on the last three versions, we prioritize staying current with evolving technology landscapes. This enables us to swiftly adapt to advancements in Kubernetes and OpenShift environments, incorporating the latest enhancements, fixes, and optimizations into our platform.

This support model not only fosters innovation but also enables us to deliver a secure, high-performing, and dependable KubeRocketCI that meets the dynamic needs of our users and exceeds expectations for reliability and functionality.

Get acquainted with the list of the latest releases and component versions on which the platform is tested and verified. The **EKS Version** column gives the lowest Kubernetes version that each release supports. The row of a release in development is not a test result.

:::tip Professional Services
  You can leverage our [professional services](https://kuberocketci.io/pricing) to upgrade your platform to the latest version or perform migration from Unsupported to Supported versions.
:::

|[Release Version](https://github.com/epam/edp-install/blob/master/RELEASES.md)|Release Date|[EKS Version](https://aws.amazon.com/eks/)|[OpenShift Version](https://github.com/okd-project/okd/releases)|
|:-:|:-:|:-:|:-:|
|3.18 |In development|1.34+|N/A|
|3.17 |Dec 17, 2026|1.34+|N/A|
|3.16 |Oct 20, 2026|1.34+|N/A|
|3.15 |Aug 10, 2026|1.34+|N/A|
|<span style={{ color: "gray" }}>3.14 </span> |<span style={{ color: "gray" }}>Jul 14, 2026</span>|<span style={{ color: "gray" }}>1.34+</span>|<span style={{ color: "gray" }}>N/A</span>|
|<span style={{ color: "gray" }}>3.13 </span> |<span style={{ color: "gray" }}>Mar 27, 2026</span>|<span style={{ color: "gray" }}>1.34+</span>|<span style={{ color: "gray" }}>N/A</span>|
|<span style={{ color: "gray" }}>3.12 </span> |<span style={{ color: "gray" }}>Jul 22, 2025</span>|<span style={{ color: "gray" }}>1.32+</span>|<span style={{ color: "gray" }}>N/A</span>|
|3.11 |Mar 21, 2025|1.29+|N/A|
|<span style={{ color: "gray" }}>3.9 </span> |<span style={{ color: "gray" }}>Jun 13, 2024</span>|<span style={{ color: "gray" }}>1.26+</span>|<span style={{ color: "gray" }}>4.12</span>|
|<span style={{ color: "gray" }}>3.8 </span> |<span style={{ color: "gray" }}>Mar 12, 2024</span>|<span style={{ color: "gray" }}>1.26+</span>|<span style={{ color: "gray" }}>4.12</span>|
|<span style={{ color: "gray" }}>3.7 </span> |<span style={{ color: "gray" }}>Dec 15, 2023</span>|<span style={{ color: "gray" }}>1.26+</span>|<span style={{ color: "gray" }}>4.12</span>|

