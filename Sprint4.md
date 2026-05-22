# Sprint 4

* [Value proposition](#Value-proposition)
* [Micro-optimization analysis](#Micro-optimization)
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


## Business Questions implemented for Sprint 4

1. **Type 3:** What is the ratio of exercises recorded live against the exercises logged manually. If the ratio is too low, it means most users are logging exercises manually, and that could indicate the the live recording does not provide a good user experience. Thus, live recording must be improved so users use the feature during their pet's exercise.
5. **Type 5:** What are the most frequently registered types of medications and administration routes on the app?
- This question allows us to identify which medication-related functionalities are the most relevant for users and which ones may require improvements or expansion. For example, if most registered medications are oral treatments, we could prioritize features such as dosage calculators, or simplified oral-treatment workflows, while less-used functionalities could be redesigned or deprecated. Additionally, aggregated and anonymized medication trends could provide valuable insights for veterinary companies and pet pharmacies, helping them identify which types of medications are most commonly used and potentially prioritize production or distribution strategies. This is considered a Type* question because it combines Type 3 with Type 4.