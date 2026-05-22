# Sprint 4

* [Value proposition](#Value-proposition)
* [Micro-optimization analysis](#business-questions)
* [Functionalities and Design Details](#functionalities-and-design-details)
    * [Functionalities](#functionalities)
    * [Business Questions](#business-questions-implemented-for-sprint-4)
    * [Multi-threading/ Concurrency](#multi-threading-concurrency)
    * [Local Storage](#local-storage)
    * [Eventual Connectivity](#eventual-connectivity)
    * [Caching](#caching)

## Value Proposition

## Micro-optimization

### Flutter

### Kotlin

#### Scenario: Create Pet

##### Before Micro-optimization

- GPU Rendering Analysis:

![](https://github.com/user-attachments/assets/1cddabb9-2378-4a69-9353-9e16fcb1d426)

- Overdraw:

![](https://github.com/user-attachments/assets/d31db52c-2163-4f04-9cc7-4604db34c417)

- Memory Management

_Heap Dump _

![](https://github.com/user-attachments/assets/bff93965-ffc4-43d8-b7d0-7aedfb96beac)

_Live Telemetry_

![](https://github.com/user-attachments/assets/0a1b7a5b-7c79-4608-8d90-34373be41e72)

Garbage Collector

![](https://github.com/user-attachments/assets/c5fb7cd1-7658-4210-adcf-7588b9388400)

- Threading 

##### After Micro-optimization


## Business Questions

1. **Type 3:** What is the ratio of exercises recorded live against the exercises logged manually. If the ratio is too low, it means most users are logging exercises manually, and that could indicate the the live recording does not provide a good user experience. Thus, live recording must be improved so users use the feature during their pet's exercise.