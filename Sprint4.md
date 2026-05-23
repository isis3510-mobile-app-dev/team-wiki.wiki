# Sprint 4

* [Value proposition](#Value-proposition)
* [Micro-optimization analysis](#Micro-optimization)
    * [Flutter](#flutter)
    * [Kotlin](#kotlin)
* [Functionalities and Design Details](#functionalities-and-design-details)
    * [Functionalities](#functionalities)
    * [Business Questions](#business-questions-implemented-for-sprint-4)
    * [Multi-threading/ Concurrency](#multi-threading-concurrency)
    * [Local Storage](#local-storage)
    * [Eventual Connectivity](#eventual-connectivity)
    * [Caching](#caching)
* [Ethics video](#Ethics-Video)

## Value Proposition

Our application provides a smart and centralized digital health ecosystem for pets, designed to help pet owners manage medical records, medications, vaccinations, exercise routines, and emergency identification in a single platform. The app combines NFC technology, intelligent health analysis, behavioral monitoring, and centralized online pet management, allowing owners to securely access their pets’ information from anywhere in the world. This improves preventive care, treatment adherence, and pet safety.

### Justification

The implemented features directly support this value proposition by addressing common problems faced by pet owners, such as fragmented medical information, forgotten medications or vaccines, and difficulties identifying lost pets.

The NFC Identity Management feature provides immediate access to essential pet information in emergency situations, increasing the probability of safely recovering lost pets. Additionally, the application allows users to report lost pets and share their last known location, enabling other people to identify the pet through the NFC tag and quickly contact the owner. This creates a stronger emergency and recovery ecosystem that improves pet safety.

Meanwhile, the Vaccination Schedule Analyzer and smart alerts promote preventive healthcare by identifying overdue or missing vaccines and encouraging users to keep records updated.

The Medication Management module and Daily Medication Tracker improve treatment adherence by helping owners consistently administer medications and maintain organized health timelines. Additionally, exercise tracking and behavioral analytics help owners monitor healthy routines and allow the development team to improve features based on real usage data.

The collected data also supports business value by enabling insights into user behavior, medication trends, and engagement with smart notifications. These insights can improve personalization, optimize the user experience, and create opportunities for partnerships with veterinary clinics, pet pharmacies, and pet-related companies.

Finally, the freemium revenue model supports accessibility and growth by allowing users to access essential pet-care functionalities for free, while premium subscriptions unlock advanced features such as multiple owners, smart personalized notifications, unlimited document storage, and an ad-free experience.

## Micro-optimization

### Flutter

#### Scenario: Home and Pets Image Rendering

For Flutter, we optimized the pet thumbnails shown in the Home and Pets screens. These images are visually small, but before the change they could still be decoded and cached as much larger images. That created unnecessary raster work when the user opened Home, moved to Pets, and scrolled the pet list.

##### Flow Tested

| Home | Pets |
|---|---|
| <img width="260" alt="01_before_emulator_home" src="https://github.com/user-attachments/assets/f66752a3-e923-44ed-9cec-771d2667acf8" /> | <img width="260" alt="02_before_emulator_pets" src="https://github.com/user-attachments/assets/cdf9176c-a13f-4e8d-9f88-a4744c04d11e" /> |

The profiling issue appeared while rendering and scrolling these repeated pet cards. DevTools showed janky frames, high raster time, and repeated `Canvas.saveLayer()` calls.

##### Before Micro-optimization

The main problem was visible in Flutter DevTools Performance. The selected frame went over the 16 ms budget by a lot, especially in the raster phase.

Performance timeline:

<img width="900" alt="03_before_devtools_performance_timeline" src="https://github.com/user-attachments/assets/a74fe75e-3103-4ae3-9d9a-1791566e1604" />

Frame analysis:

<img width="900" alt="04_before_devtools_frame_analysis" src="https://github.com/user-attachments/assets/9348b68c-bc66-43d0-9769-e0f1944c6e7c" />

| Metric | Before |
|---|---:|
| Selected Flutter frame | 1700 |
| UI time | 23.7 ms |
| Raster time | 65.8 ms |
| Build phase | 17.4 ms |
| Layout phase | 4.6 ms |
| `Canvas.saveLayer()` calls | 27 |
| DevTools warning | `Raster Jank Detected` |

The memory view also showed avoidable pressure during the same scenario.

| Metric | Before |
|---|---:|
| Dart heap | 21.1 MB |
| `RenderPictureVectorGraphic` instances | 94 |
| `VectorGraphic` instances | 85 |
| `SvgPicture` instances | 89 |

<details>
<summary>Additional before evidence: Memory, GC, and CPU</summary>

<br>

Memory:

<img width="900" alt="05_before_devtools_memory_live" src="https://github.com/user-attachments/assets/74ef99f0-c98b-4f1e-8ef7-93d80a3a81af" />

Garbage collector:

<img width="900" alt="06_before_devtools_memory_after_gc_heap" src="https://github.com/user-attachments/assets/ae079a75-b550-49d3-ad81-824b6dc7f854" />

CPU profiler:

<img width="900" alt="07_before_devtools_cpu_profiler_bottom_up" src="https://github.com/user-attachments/assets/115d2cd2-250b-4eef-a711-2aa279519bb5" />

</details>

##### Micro-optimization Implementation

We implemented two small changes. The UI stayed the same; only the image rendering path changed.

| Micro-optimization | File | What changed |
|---|---|---|
| Limit Home thumbnail decode/cache size | `lib/presentation/pages/home/widgets/pet_card.dart` | Added `_thumbnailCacheSize = 128`, used `maxWidth`, `maxHeight`, and `ResizeImage` |
| Limit Pets thumbnail size and reduce compositing | `lib/presentation/pages/pets/widgets/pet_card.dart` | Added `_thumbnailCacheSize = 192`, used memory/disk cache limits, changed `Clip.antiAlias` to `Clip.hardEdge`, and disabled thumbnail fades |

This matters because the Home thumbnail is only `65x65`, and the Pets thumbnail is only `96x96`. Decoding much larger images for those slots wastes memory and increases raster cost.

<details>
<summary>Code evidence</summary>

<br>

Home thumbnail change:

<img width="900" alt="19_code_diff_home_pet_card" src="https://github.com/user-attachments/assets/4a6dd0d5-abef-49f7-af96-5d2fc7139086" />

Pets thumbnail change:

<img width="900" alt="20_code_diff_pets_pet_card" src="https://github.com/user-attachments/assets/d0eeac56-dc59-4f02-97b0-6ed14da8e325" />

Lines to show in code screenshots:

| File | Lines |
|---|---|
| `lib/presentation/pages/home/widgets/pet_card.dart` | `15`, `46-57` |
| `lib/presentation/pages/pets/widgets/pet_card.dart` | `183`, `200`, `212-232` |

</details>

##### After Micro-optimization

After the change, the visual flow stayed the same.

| Home | Pets |
|---|---|
| <img width="260" alt="11_after_emulator_home" src="https://github.com/user-attachments/assets/28510ec8-bd4a-4979-a468-1aa9b15f61c4" /> | <img width="260" alt="12_after_emulator_pets" src="https://github.com/user-attachments/assets/dd25827e-73c1-44f5-9c1d-81815be7e3c6" /> |

The important part is that the selected frame moved under the 16 ms frame budget on the warm interaction pass.

Performance timeline:

<img width="900" alt="14_after_devtools_performance_timeline" src="https://github.com/user-attachments/assets/063d3a8e-3dd5-40ad-91ff-a8055f24705b" />

Frame analysis:

<img width="900" alt="15_after_devtools_frame_analysis" src="https://github.com/user-attachments/assets/7cd6a8ff-532a-4138-b498-4a61c74b3674" />

| Metric | After |
|---|---:|
| Selected Flutter frame | 704 |
| UI time | 1.2 ms |
| Raster time | 10.5 ms |
| Build phase | 0.8 ms |
| DevTools result | `No suggestions for this frame - no jank detected` |

The first pass after resizing still had some work to do, but the `Canvas.saveLayer()` warning was reduced from `27` calls to `5`. On the warm pass, the selected frame had no jank warning.

Memory also improved:

| Metric | After |
|---|---:|
| Dart heap | 17.8 MB |
| `RenderPictureVectorGraphic` instances | 43 |
| `VectorGraphic` instances | 43 |
| `SvgPicture` instances | 43 |

<details>
<summary>Additional after evidence: Memory, GC, and CPU</summary>

<br>

Memory:

<img width="900" alt="16_after_devtools_memory_live" src="https://github.com/user-attachments/assets/3d1ca61f-a77c-45dc-a978-96a44cf4c546" />

Garbage collector:

<img width="900" alt="17_after_devtools_memory_after_gc_heap" src="https://github.com/user-attachments/assets/503baaab-6ce9-46ed-bd04-24af3d9a1310" />

CPU profiler:

<img width="900" alt="18_after_devtools_cpu_profiler_bottom_up" src="https://github.com/user-attachments/assets/4eda0c0f-c899-498c-9d5d-40fe445abaaa" />

</details>

##### Results Summary

| Metric | Before | After |
|---|---:|---:|
| Selected frame UI time | 23.7 ms | 1.2 ms |
| Selected frame raster time | 65.8 ms | 10.5 ms |
| `Canvas.saveLayer()` warning | 27 calls | 5 calls on first pass / no jank on warm pass |
| Dart heap | 21.1 MB | 17.8 MB |
| `RenderPictureVectorGraphic` instances | 94 | 43 |
| `VectorGraphic` instances | 85 | 43 |
| `SvgPicture` instances | 89 | 43 |

##### Justification

This optimization is valid because the pet images are rendered as fixed-size thumbnails. Giving Flutter explicit thumbnail cache sizes avoids decoding images at a larger size than the UI needs.

The change also reduces compositing work by using `Clip.hardEdge` for the thumbnail container and removing fade animations that are unnecessary for these small repeated images.

Overall, the app renders the same UI with less raster work and lower memory pressure.

### Kotlin

####  Canvas allocations in WeightLineGraph (CPU + GC)

Inside the WeightLineGraph component, the Canvas drawing block is currently allocating new objects—such as Paint, Path, and temporary lists from drop(1), while repeatedly formatting text on every single frame. Because Canvas drawing happens up to 120 times per second, these constant allocations force the system's garbage collector to work overtime cleaning up short-lived memory. This creates unnecessary CPU overhead and memory pressure during frequent UI actions like tapping, changing ranges, or recomposing. This problem leads to noticeable frame drops, stuttering, and UI jank on mid-to-low-end devices, which can easily be fixed by moving these initializations outside of the drawing block and reusing them. 

To try out the scenario, we create different data to check data allocation behavior regarding the WeightLineGraph, by doing so we present the following results:

![](https://github.com/user-attachments/assets/b8d2e7b0-550f-4cd3-a45a-db3b0a8c7b16)

The original code is found in WeightTrackerScreen.kt

<details>
<summary><b>Original Source Code</b></summary>

```
kotlin
@Composable
private fun WeightLineGraph(
    logs: List<WeightLog>,
    selectedLogId: String?,
    unit: String,
    window: WeightGraphWindow,
    onLogSelected: (WeightLog?) -> Unit
) {
    val lineColor = MaterialTheme.colorScheme.secondary
    val gridColor = MaterialTheme.colorScheme.outlineVariant.copy(alpha = 0.6f)
    val pointColor = MaterialTheme.colorScheme.primary
    val selectedColor = MaterialTheme.colorScheme.error
    val labelColor = MaterialTheme.colorScheme.onSurfaceVariant

    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(260.dp)
            .border(1.dp, gridColor, RoundedCornerShape(12.dp))
            .padding(12.dp),
        contentAlignment = Alignment.Center
    ) {
        if (logs.isEmpty()) {
            Text(
                "Add logs to see a trend",
                color = labelColor,
                style = MaterialTheme.typography.bodyMedium
            )
            return@Box
        }

        Canvas(
            modifier = Modifier
                .fillMaxSize()
                .pointerInput(logs, selectedLogId, unit, window) {
                    detectTapGestures { offset ->
                        onLogSelected(findNearestLog(offset, size, logs, unit, window))
                    }
                }
        ) {
            val canvasSize = IntSize(size.width.toInt(), size.height.toInt())
            val points = chartOffsets(canvasSize, logs, unit, window)
            val chartLeft = 44f
            val chartTop = 12f
            val chartRight = size.width - 12f
            val chartBottom = size.height - 34f

            repeat(4) { index ->
                val y = chartTop + ((chartBottom - chartTop) * index / 3f)
                drawLine(gridColor, Offset(chartLeft, y), Offset(chartRight, y), strokeWidth = 1f)
            }

            val (minWeight, maxWeight) = weightBounds(logs, unit)
            drawContext.canvas.nativeCanvas.apply {
                val paint = android.graphics.Paint().apply {
                    color = labelColor.toArgb()
                    textSize = 24f
                    isAntiAlias = true
                    textAlign = android.graphics.Paint.Align.RIGHT
                }
                repeat(4) { index ->
                    val value = maxWeight - ((maxWeight - minWeight) * index / 3f)
                    val y = chartTop + ((chartBottom - chartTop) * index / 3f) + 8f
                    drawText(String.format(Locale.US, "%.1f", value), chartLeft - 8f, y, paint)
                }
            }

            if (points.size == 1) {
                drawCircle(
                    color = if (logs.first().id == selectedLogId) selectedColor else pointColor,
                    radius = if (logs.first().id == selectedLogId) 8f else 6f,
                    center = points.first()
                )
            } else {           
                val path = Path().apply {
                    moveTo(points.first().x, points.first().y)
                    points.drop(1).forEach { lineTo(it.x, it.y) }
                }
                drawPath(path, lineColor, style = Stroke(width = 5f, cap = StrokeCap.Round))
                points.forEachIndexed { index, point ->
                    val selected = logs[index].id == selectedLogId
                    drawCircle(androidx.compose.ui.graphics.Color.White, radius = if (selected) 10f else 8f, center = point)
                    drawCircle(
                        color = if (selected) selectedColor else pointColor,
                        radius = if (selected) 7f else 5f,
                        center = point
                    )
                }
            }
        }
    }
}
```
</details>

The Memory Profiler capture clearly confirms the allocation issue inside the WeightLineGraph drawing block, showing a high volume of short-lived objects being generated in the app heap. Specifically, the profiler recorded 433 allocations for android.graphics.Paint (along with 530 related font metric objects) and 118 allocations for android.graphics.Path, both of which should ideally remain at zero during a steady rendering state. Most notably, the text formatting and string manipulation operations triggered a massive spike of 23,456 String allocations and 6,837 StringBuilder allocations. Because these graphic and text objects are continuously recreated rather than reused, they create heavy, unnecessary garbage collection pressure that directly threatens smooth UI performance during graph interactions.

Taking into account this performance, we improved the weight chart's rendering efficiency by moving expensive object creation out of the Canvas drawing loop. Instead of generating a new Paint object, building temporary lists, and formatting label strings on every single frame, we now use Compose’s remember block to safely store and reuse these objects. Y-axis text labels are now precomputed only when the input data actually changes, and we switched to index-based loops to completely eliminate temporary list allocations. While the chart's visual appearance and behavior remain identical, this change drastically reduces CPU and memory work, eliminating garbage collection spikes and ensuring smooth, stutter-free performance when users tap data points or switch date ranges.

<details>
<summary><b>Optimized Source Code</b></summary>

```
kotlin
@Composable
private fun WeightLineGraph(
    logs: List<WeightLog>,
    selectedLogId: String?,
    unit: String,
    window: WeightGraphWindow,
    onLogSelected: (WeightLog?) -> Unit
) {
    val lineColor = MaterialTheme.colorScheme.secondary
    val gridColor = MaterialTheme.colorScheme.outlineVariant.copy(alpha = 0.6f)
    val pointColor = MaterialTheme.colorScheme.primary
    val selectedColor = MaterialTheme.colorScheme.error
    val labelColor = MaterialTheme.colorScheme.onSurfaceVariant

    val axisPaint = remember {
        android.graphics.Paint().apply {
            textSize = 24f
            isAntiAlias = true
            textAlign = android.graphics.Paint.Align.RIGHT
        }
    }

    val yAxisLabels = remember(logs, unit) {
        if (logs.isEmpty()) emptyList()
        else {
            val (minWeight, maxWeight) = weightBounds(logs, unit)
            List(4) { index ->
                val value = maxWeight - ((maxWeight - minWeight) * index / 3f)
                String.format(Locale.US, "%.1f", value)
            }
        }
    }

    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(260.dp)
            .border(1.dp, gridColor, RoundedCornerShape(12.dp))
            .padding(12.dp),
        contentAlignment = Alignment.Center
    ) {
        if (logs.isEmpty()) {
            Text(
                "Add logs to see a trend",
                color = labelColor,
                style = MaterialTheme.typography.bodyMedium
            )
            return@Box
        }

        Canvas(
            modifier = Modifier
                .fillMaxSize()
                .pointerInput(logs, selectedLogId, unit, window) {
                    detectTapGestures { offset ->
                        onLogSelected(findNearestLog(offset, size, logs, unit, window))
                    }
                }
        ) {
            val canvasSize = IntSize(size.width.toInt(), size.height.toInt())
            val points = chartOffsets(canvasSize, logs, unit, window)
            val chartLeft = 44f
            val chartTop = 12f
            val chartRight = size.width - 12f
            val chartBottom = size.height - 34f

            repeat(4) { index ->
                val y = chartTop + ((chartBottom - chartTop) * index / 3f)
                drawLine(gridColor, Offset(chartLeft, y), Offset(chartRight, y), strokeWidth = 1f)
            }

            axisPaint.color = labelColor.toArgb()
            drawContext.canvas.nativeCanvas.apply {
                repeat(4) { index ->
                    val y = chartTop + ((chartBottom - chartTop) * index / 3f) + 8f
                    drawText(yAxisLabels[index], chartLeft - 8f, y, axisPaint)
                }
            }

            if (points.size == 1) {
                drawCircle(
                    color = if (logs.first().id == selectedLogId) selectedColor else pointColor,
                    radius = if (logs.first().id == selectedLogId) 8f else 6f,
                    center = points.first()
                )
            } else {
                val path = Path().apply {
                    moveTo(points.first().x, points.first().y)
                    for (i in 1 until points.size) {
                        lineTo(points[i].x, points[i].y)
                    }
                }

                drawPath(path, lineColor, style = Stroke(width = 5f, cap = StrokeCap.Round))

                points.forEachIndexed { index, point ->
                    val selected = logs[index].id == selectedLogId
                    drawCircle(
                        color = androidx.compose.ui.graphics.Color.White,
                        radius = if (selected) 10f else 8f,
                        center = point
                    )
                    drawCircle(
                        color = if (selected) selectedColor else pointColor,
                        radius = if (selected) 7f else 5f,
                        center = point
                    )
                }
            }
        }
    }
}
```
</details>

Applying this chances generates the following effects in Memory Allocation.

![](https://github.com/user-attachments/assets/1d15b62b-f9d1-4c3e-bfd4-1727ac93992c)


The micro-optimization successfully reduced memory pressure by cutting down the continuous creation of short-lived objects during rendering. By caching graphic primitives and precomputing labels, Paint allocations dropped from 433 to 299, Path allocations fell from 118 to 74, and redundant String allocations decreased from 23,456 to 21,499 (with StringBuilder instances dropping from 6,837 to 5,072). Crucially, while the first capture showed zero memory cleanup, the optimized app now actively recycles resources—registering 8,680 String deallocations and 1,344 StringBuilder deallocations. By significantly lowering the number of active allocations and allowing the system to clean up memory efficiently, we reduced CPU overhead and eliminated garbage collection spikes, ensuring a smooth, stutter-free frame rate during chart interactions.

### Simpler Calendar Markers Micro-Optimization

The user scenario is: "As a user I want to check the vaccines and events I have scheduled for a whole month". The user goes to the calendar view, then they filter dates for the whole month, and filter specifically by vaccine and event entities. You can see the example [here](https://uniandes-my.sharepoint.com/:v:/g/personal/d_tobonm2_uniandes_edu_co/IQBsgLqGZoyIS6Azm77LeRh0AeYmF9Cn4VgtmBrXQNd4sAE?e=ORTsiy).

In ```CalendarScreen.kt``` we optimize one Compose expression so the merged calendar marker set is not recreated on every recomposition. This means that when I filter dates on the calendar view, memory allocations are reduced by saving marked dates on a rememberable object.

Current code recomputes this on every Calendar recomposition, creating a new combined collection even when the event/vaccine/medicine dates did not change. Selecting dates, changing months, or switching filters recomposes the screen, and all date markers are recomputed:

```
kotlin

markedDates = uiState.allEventDates + uiState.allVaccineDates + uiState.allMedicineDates,

```

Profiling with the option "Track Memory Consumption" these are the results BEFORE the micro-optimization:

<details>
<summary><b>Profiler Graphs</b></summary>

![](https://github.com/user-attachments/assets/5b21754f-1101-4e9a-9f14-d069e35cb1cc)

![](https://github.com/user-attachments/assets/3e756839-8625-48d9-b15a-7e0d927b97cf)

![](https://github.com/user-attachments/assets/879d95af-ee9b-4cf8-ab38-c9670f9728fa)

</details>

The code optimization:

In ```app/src/main/java/com/example/petcare/ui/screens/calendar/CalendarScreen.kt```, after the existing ```medicinesForRange``` block around lines 81-88, the following lines were added:
```
kotlin

val markedDates = remember(
    uiState.allEventDates,
    uiState.allVaccineDates,
    uiState.allMedicineDates
) {
    uiState.allEventDates + uiState.allVaccineDates + uiState.allMedicineDates
}

```

And the line:

```
kotlin

markedDates = uiState.allEventDates + uiState.allVaccineDates + uiState.allMedicineDates,
```
was changed for:

```
kotlin
markedDates = markedDates,
```

After the change, allocations from the marker-set merge should drop during date taps, filter changes, and month changes because ```markedDates``` is only rebuilt when the underlying event/vaccine/medicine date sets change.

Profiling with the option "Track Memory Consumption" these are the results AFTER the micro-optimization:

<details>
<summary><b>Profiler Graphs</b></summary>

![](https://github.com/user-attachments/assets/b1b6256d-152e-49d3-afbe-9db196ec5d6e)

![](https://github.com/user-attachments/assets/8cc51cdd-276e-4cdb-b94b-67e81458f84d)

![](https://github.com/user-attachments/assets/82eb2d4b-99f7-45bd-accc-48d3aa13a667)

</details>

Total memory usage decreased from 447.8 MB to 384.6 MB, a 14% decrease on overall memory usage during the scenario, which was caused mainly by a Java and Native heap usage, the sections related to the objects that stored the marked dates: LinkedHasMaps and ArrayMaps.

The following is a table describing the improvements observed on the graphs:

| Metric | Before | After | Porcentual decrease (metric improvement) |
|---|---|---|---|
| LinkedHashMap entries allocations | 528 | 60 | 88.64% |
| LinkedHashMap entries size (kb) | 16,896 | 1,920 | 88.64% |
| LinkedHashMaps allocations | 51 | 28 | 45.10% |
| LinkedHashMaps size (kb) | 2,856 | 1,568 | 45.10% |
| ArrayList allocations | 1,945 | 1,349 | 30.64% |
| ArrayList size (kb) | 48,680 | 32,376 | 30.64% |

The biggest improvement is on the allocations of the entries, as the marked dates are the ones that change the most and are the entries on the LinkedHashMaps. We can conclude the micro-optimization was successful. 


####  Reducing Janky Frames and GPU Workload

This micro-optimization focuses on the rendering of the application when navigating the Lost Pets tab and the Lost Pet detail. This is the main focus as using the profiling tool for the system trace actions, we found out that there were some janky frames due to processes related to rendering problems. As can be seen on the following image, this process took too much time which led to missed deadlines for the frames and an increased CPU usage which peaked at 76%. 


![](https://github.com/user-attachments/assets/a44f6ed5-e53e-4b68-8bec-3d89340f55ce)

The main source of conflict for this was found on the screens for the lost pet screen and lost pet detail as they took too much time to render and consumed a lot of GPU resources. The following image shows the GPU rendering for these screens where there are certain peaks over the 16ms threshold, which is not ideal. 

![](https://github.com/user-attachments/assets/3ddf6b0d-cc3e-4abb-bceb-4864d796fb70)

Upon reviewing the code, we found out that the rendering of the cards elements, the background color for the card area, and the use of of lazy columns in parents box allowed for a change in the UI which allowed for better performance. 

Previously the code was: 

<details>
<summary><b>Original Source Code</b></summary>

```
kotlin
Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        shape = RoundedCornerShape(16.dp),
        elevation = CardDefaults.cardElevation(6.dp),
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surface,
        )
    ) {
        Column {
            Box {

                AsyncImage(
                    model = photoUrl ?: com.example.petcare.R.drawable.pet,
                    contentDescription = null,
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(180.dp)
                        .clip(RoundedCornerShape(12.dp)),
                    contentScale = ContentScale.Crop
                )
       
                Box(
                    modifier = Modifier
                        .padding(8.dp)
                        .background(Color.White, shape = RoundedCornerShape(50))
                        .padding(horizontal = 16.dp, vertical = 3.dp)
                        .align(Alignment.TopStart)
                ) {
                    Text(
                        text = "Lost",
                        color = Color.Red,
                        fontWeight = FontWeight.Bold
                    )
                }

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    modifier = Modifier
                        .padding(8.dp)
                        .background(Color.Black.copy(alpha = 0.4f), shape = RoundedCornerShape(50))
                        .padding(horizontal = 18.dp, vertical = 3.dp)
                        .align(Alignment.TopEnd)
                ) {
                    Icon(
                        imageVector = Icons.Default.AccessTime,
                        contentDescription = null,
                        tint = Color.White,
                        modifier = Modifier.size(16.dp)
                    )
                    Spacer(modifier = Modifier.width(4.dp))
                    Text(text = timeAgo, color = Color.White)
                }
            }

            Column(modifier = Modifier.padding(12.dp)) {
                Box(
                    modifier = Modifier
                        .background(MaterialTheme.colorScheme.primary, shape = RoundedCornerShape(50))
                        .padding(horizontal = 12.dp, vertical = 4.dp)
                ) {
                    Text(
                        text = petType,
                        color = MaterialTheme.colorScheme.secondary,
                        fontFamily = RobotoMedium,
                        fontSize = 10.sp,
                        fontWeight = FontWeight.Bold
                    )
                }

                Spacer(modifier = Modifier.height(8.dp))

                Text(
                    text = petName,
                    fontWeight = FontWeight.Bold,
                    fontSize = 18.sp
                )

                Spacer(modifier = Modifier.height(8.dp))

            
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 4.dp)
                        .background(
                            color = MaterialTheme.colorScheme.primary.copy(alpha = 0.5f),
                            shape = RoundedCornerShape(50)
                        )
                        .padding(horizontal = 12.dp, vertical = 8.dp)
                ) {
                    Row(
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.Start,
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Icon(
                            imageVector = Icons.Outlined.LocationOn,
                            contentDescription = null,
                            tint = MaterialTheme.colorScheme.secondary
                        )
                        Spacer(modifier = Modifier.width(4.dp))
                        Text(text = "Last Seen: $lastSeenLocation",
                            fontWeight = FontWeight.Bold,
                            color = MaterialTheme.colorScheme.tertiary,
                            fontSize = 10.sp,
                            fontFamily = RobotoMedium
                        )
                    }
                }
                Spacer(modifier = Modifier.height(12.dp))

                HorizontalDivider(Modifier, DividerDefaults.Thickness, color = Color.LightGray)

                Spacer(modifier = Modifier.height(12.dp))

                
                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Row(verticalAlignment = Alignment.CenterVertically) {

                        val initials = ownerName
                            .split(" ")
                            .mapNotNull { it.firstOrNull()?.uppercase() }
                            .take(2)
                            .joinToString("")

                        Box(
                            modifier = Modifier
                                .size(40.dp)
                                .clip(CircleShape)
                                .background(MaterialTheme.colorScheme.secondary),
                            contentAlignment = Alignment.Center
                        ) {
                            Text(
                                text = initials,
                                color = MaterialTheme.colorScheme.primary,
                                fontWeight = FontWeight.Bold
                            )
                        }

                        Spacer(modifier = Modifier.width(8.dp))

                        Column {
                            Text(text = ownerName, fontWeight = FontWeight.Bold)
                            Text(text = "Owner", color = Color.Gray, fontSize = 12.sp)
                        }
                    }

                    Button(
                        onClick = onCallClick,
                        enabled = isCallEnabled,
                        colors = ButtonDefaults.buttonColors(
                            containerColor = if (isCallEnabled)
                                MaterialTheme.colorScheme.secondary
                            else
                                Color.Gray
                        )
                    ) {
                        Icon(
                            imageVector = Icons.Default.Call,
                            contentDescription = "Call"
                        )
                        Spacer(modifier = Modifier.width(3.dp))
                        Text("Call")
                    }
                }
            }
        }
    }
}

```
</details>

The applied optimizations included replacing a card for a box with a shadow modifier, which is a low cost component, trying to flatten some of the layout by unnesting Boxes and columns which were not necessary, and removing duplicate background and clipping options. Then the code was rewritten as follows:

<details>
<summary><b>Optimized Source Code</b></summary>

```
kotlin

 Box(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp)
            .shadow(elevation = 6.dp, shape = RoundedCornerShape(16.dp), clip = false)
            .clip(RoundedCornerShape(16.dp))
    ) {
        Column {

            Box(modifier = Modifier.fillMaxWidth().height(180.dp)) {

                AsyncImage(
                    model = photoUrl ?: com.example.petcare.R.drawable.pet,
                    contentDescription = null,
                    modifier = Modifier
                        .fillMaxSize()
                        .clip(RoundedCornerShape(12.dp)),
                    contentScale = ContentScale.Crop
                )

                Box(
                    modifier = Modifier
                        .padding(8.dp)
                        .background(Color.White, shape = RoundedCornerShape(50))
                        .padding(horizontal = 16.dp, vertical = 3.dp)
                        .align(Alignment.TopStart)
                ) {
                    Text(
                        text = "Lost",
                        color = Color.Red,
                        fontWeight = FontWeight.Bold
                    )
                }

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    modifier = Modifier
                        .padding(8.dp)
                        .background(Color.Black.copy(alpha = 0.4f), shape = RoundedCornerShape(50))
                        .padding(horizontal = 18.dp, vertical = 3.dp)
                        .align(Alignment.TopEnd)
                ) {
                    Icon(
                        imageVector = Icons.Default.AccessTime,
                        contentDescription = null,
                        tint = Color.White,
                        modifier = Modifier.size(16.dp)
                    )
                    Spacer(modifier = Modifier.width(4.dp))
                    Text(text = timeAgo, color = Color.White)
                }
            }

            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .background(MaterialTheme.colorScheme.surface)
                    .padding(12.dp)
            ) {

                Box(
                    modifier = Modifier
                        .background(MaterialTheme.colorScheme.primary, shape = RoundedCornerShape(50))
                        .padding(horizontal = 12.dp, vertical = 4.dp)
                ) {
                    Text(
                        text = petType,
                        color = MaterialTheme.colorScheme.secondary,
                        fontFamily = RobotoMedium,
                        fontSize = 10.sp,
                        fontWeight = FontWeight.Bold
                    )
                }

                Spacer(modifier = Modifier.height(8.dp))

                Text(
                    text = petName,
                    fontWeight = FontWeight.Bold,
                    fontSize = 18.sp
                )

                Spacer(modifier = Modifier.height(8.dp))

                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 4.dp)
                        .background(
                            color = MaterialTheme.colorScheme.primary.copy(alpha = 0.5f),
                            shape = RoundedCornerShape(50)
                        )
                        .padding(horizontal = 12.dp, vertical = 8.dp)
                ) {
                    Row(
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.Start,
                        modifier = Modifier.fillMaxWidth()
                    ) {
                        Icon(
                            imageVector = Icons.Outlined.LocationOn,
                            contentDescription = null,
                            tint = MaterialTheme.colorScheme.secondary
                        )
                        Spacer(modifier = Modifier.width(4.dp))
                        Text(text = "Last Seen: $lastSeenLocation",
                            fontWeight = FontWeight.Bold,
                            color = MaterialTheme.colorScheme.tertiary,
                            fontSize = 10.sp,
                            fontFamily = RobotoMedium
                        )
                    }
                }

                Spacer(modifier = Modifier.height(12.dp))

                HorizontalDivider(Modifier, DividerDefaults.Thickness, color = Color.LightGray)

                Spacer(modifier = Modifier.height(12.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically,
                    horizontalArrangement = Arrangement.SpaceBetween,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Row(verticalAlignment = Alignment.CenterVertically) {

                        val initials = ownerName
                            .split(" ")
                            .mapNotNull { it.firstOrNull()?.uppercase() }
                            .take(2)
                            .joinToString("")

                        Box(
                            modifier = Modifier
                                .size(40.dp)
                                .clip(CircleShape)
                                .background(MaterialTheme.colorScheme.secondary),
                            contentAlignment = Alignment.Center
                        ) {
                            Text(
                                text = initials,
                                color = MaterialTheme.colorScheme.primary,
                                fontWeight = FontWeight.Bold
                            )
                        }

                        Spacer(modifier = Modifier.width(8.dp))

                        Column {
                            Text(text = ownerName, fontWeight = FontWeight.Bold)
                            Text(text = "Owner", color = Color.Gray, fontSize = 12.sp)
                        }
                    }

                    Button(
                        onClick = onCallClick,
                        enabled = isCallEnabled,
                        colors = ButtonDefaults.buttonColors(
                            containerColor = if (isCallEnabled)
                                MaterialTheme.colorScheme.secondary
                            else
                                Color.Gray
                        )
                    ) {
                        Icon(
                            imageVector = Icons.Default.Call,
                            contentDescription = "Call"
                        )
                        Spacer(modifier = Modifier.width(3.dp))
                        Text("Call")
                    }
                }
            }
        }
    }
}
```
</details>

When applying these changes, the following was the result of using the profiler once again:

![](https://github.com/user-attachments/assets/65a3d4b8-28b9-4fed-acd1-93412fc9191f)

It is worth noting that the janky frames are now gone for a similar period of execution, which is about 2 seconds longer. Additionally, the CPU usage was reduced by about 15% on the peak. When looking at the GPU rendering after applying these changes, we can observe that the rendering time also decreased reducing the amount of peaks that show and producing a behavior which almost always stays below the 16 ms threshold.

![](https://github.com/user-attachments/assets/68e63ffa-7667-4c43-84d0-9d9e3838f2fe)

With these changes, the micro-optimization for rendering on the lost pets screen was completed successfully. 
## Functionalities and Design Details

### Functionalities 

Here is the final list of features implemented in both platforms in this sprint, classified according to the requirements:

#### a. Sensor-Based Functionalities

- **S2** NFC Identity Management: Implementation of NFC Tag Anchoring and Reading. This uses the phone's Near Field Communication sensor to link a physical tag to a digital profile or instantly retrieve pet data from it.

- **S3** Document Digitalization: Integration of the Camera/Storage sensors for the Document Upload feature. This allows users to scan or upload physical vaccination cards and medical certificates directly to the cloud.

- **S2/S4** NFC Identity Management and Lost Pet Recovery: Implementation of NFC Tag Anchoring and Reading. This uses the phone's Near Field Communication sensor to link a physical tag to a digital pet profile or instantly retrieve pet data from it. In Sprint 4, this was extended to support lost pet recovery: when someone scans the NFC tag of a pet marked as lost, the app can update the pet’s latest known location and notify the owner.

#### b. Type 2 Question (Business/Behavioral)

- **S2** Veterinary Engagement Tracker: A proactive In-App Notification that answers the question: “How much time has passed since the last vet visit reported by the user?” This serves as a behavioral trigger to encourage regular check-ups and medical consistency.

- **S4** Exercise Weekly Chart: A visual chart showing the total amount of exercise sessions the pet has done every day on the last week and the average value of these days.

#### c. Context-Aware Functionalities (CAS)

- **S2** The application monitors the system’s UI context, user-defined schedules, or ambient light sensor levels to automatically toggle Dark Mode. Users can configure dark mode activation either by specific time ranges (for example, night hours) or dynamically through the device’s light sensor. This ensures the app remains accessible, comfortable, and easy to use during night-time emergencies or in low-light environments.

#### d. Smart Features

- **S2** Vaccination Schedule Analyzer: A logic layer that analyzes medical history and care patterns. It automatically cross-references the pet's age and past records to identify overdue or missing vaccines, providing the user with a prioritized list of health allerts.

#### e. User Authentication

- **S2** Secure Access Control: Implementation of the complete Log-in and Sign-up (Account Creation) flow. This ensures that sensitive medical records and pet data are securely tethered to a verified user identity, maintaining data privacy and ownership.

#### f. External Services & Backend Connectivity

- **S2** Pet Management System (CRUD): A complete set of endpoints to Create, Read, Update, and Delete pet profiles. This allows users to register new pets, update their basic info (weight, age, breed), and remove profiles if necessary, ensuring the digital record is always current.

- **S2** Vaccination Record (CRUD): Full management of the vaccines. Users can add new vaccines, view the history, update batch numbers or dates, and delete erroneous entries.

- **S2** Medical & Health Events (CRUD): A dedicated module to manage pet Events (such as surgeries, allergies, or specific symptoms). By allowing users to Create, Read, Update, and Delete these events, the app centralizes fragmented health information into a chronological timeline stored in MongoDB.

- **S4** Medication Management (CRUD): A dedicated module to manage pet medications and treatments. By allowing users to Create, Read, Update, and Delete medication records — including dosage, administration route and treatment duration, the app centralizes medication information and ensures that treatments are accurately tracked and easily accessible through a structured timeline stored in MongoDB.

- **S4** Lost Pet Reports and Public Recovery Endpoints: Backend connectivity was extended to support lost pet reports, public lost pet listings, lost pet details, owner-controlled status updates, and NFC-based sighting updates. This allows the app to keep the public recovery information synchronized with the pet profile while preserving owner control over marking pets as lost or found.

#### g. Other
- **S4** Daily Medication Tracker: A daily monitoring feature that allows caregivers to track whether medications were administered on time. Users can log administrations through a simple daily interface. The tracker stores information locally for offline access and synchronizes automatically with the backend, helping maintain treatment consistency and improving adherence to prescribed medication schedules.

- **S4** Pet Recovery Network: A public lost pet registry for Bogotá that allows users to browse pets currently marked as lost and contact the owner through call or WhatsApp. The public list only shows non-sensitive information, such as pet name, species, breed, last seen area, and basic recovery details. Owners can mark their own pets as lost or found from their pet profile, add an optional recovery note, and include emergency contacts. When a lost pet’s NFC tag is scanned, the system can update the last known location and notify the owner, creating a safer and more reliable recovery flow.

### Business Questions implemented for Sprint 4
**1. Type 2:** How much exercise time has my pet done in the last week and how does it compare to the weekly average?
- This can be shown in the user interface as a bar chart showing the last 7 days and the weekly average and help the user keep a consistent exercise habit everyday.

**2. Type 2:** Is the current state of medicine intake up to date, taking into account the medicine intake frequency? 
- If the medicine has not been completed by the end of the day, send notification to user. This allows for more app engagement and gives benefits to the user as it reminds them of supplying the medication to their pets. 

**3. Type 3:** What is the ratio of exercises recorded live against the exercises logged manually. 
- If the ratio is too low, it means most users are logging exercises manually, and that could indicate the the live recording does not provide a good user experience. Thus, live recording must be improved so users use the feature during their pet's exercise.

**4. Type 3:** How many pets are found between 12 hours of being reported as lost? 
- If the percentage of pets found is high then the function of publishing lost pets should be preserved and expanded. If not, then the function should be revised to implement notifications and allow for publishing sightings of the pet. 

**5. Type 5:** How does receiving urgent vaccine alerts relate to whether users add or edit vaccination records?
- This question helps us understand whether smart health alerts are actually influencing user behavior. The app tracks when users view urgent vaccine alerts, such as missing, overdue, or expired vaccines, and compares that with whether they later add or edit vaccination records. This is useful because if users frequently view alerts but do not update their records, the alert design, wording, or action flow may need improvement. If users do update records after seeing alerts, it suggests that the smart alert system is effectively encouraging preventive health management.

**6. Type 5:** What are the most frequently registered types of medications and administration routes on the app?
- This question allows us to identify which medication-related functionalities are the most relevant for users and which ones may require improvements or expansion. For example, if most registered medications are oral treatments, we could prioritize features such as dosage calculators, or simplified oral-treatment workflows, while less-used functionalities could be redesigned or deprecated. Additionally, aggregated and anonymized medication trends could provide valuable insights for veterinary companies and pet pharmacies, helping them identify which types of medications are most commonly used and potentially prioritize production or distribution strategies. This is considered a Type* question because it combines Type 3 with Type 4.


### Multi-threading/ Concurrency

**Flutter**

The Flutter team implemented concurrency mainly through asynchronous tasks, real-time listeners, and background processing when needed:

- Future: Used to run tasks without blocking the app, such as loading data from the API, reading local storage, handling files, uploading attachments, using cache, and retrying pending sync operations.
  - Used with async/await to keep the app responsive while loading pets, vaccines, events, medicines, profiles, and attachments.
  - Used with handlers to update the upload status when an attachment succeeds or fails.
  - Used with Future.wait to load several pieces of information at the same time, especially in Home, Records, Calendar, Pets, Vaccines, Events, Medicines, and Smart Alerts.
  - Pet Recovery Network: The lost pets list, lost pet detail, owner lost mode, and NFC scan recovery flow use asynchronous API calls with Future and async/await. This keeps the UI responsive while loading public lost pet data, updating owner-controlled lost/found status, sending NFC sighting updates, and refreshing the latest known location after backend confirmation.

- Stream: Used for real-time updates such as authentication status, ambient light changes, and connectivity changes.

- Isolates: Used to process image attachments in the background before uploading them, so resizing and compression do not freeze the app.

**Kotlin**

To meet the technical requirements, we implemented multi-threading asynchronous strategies  using Kotlin Coroutines and Work Manager:

- Asynchronous Implementation: Applied multi-threading asynchronous strategies  by utilizing Coroutine Dispatchers to manage Input/Output and Main thread operations, ensuring the app remains responsive during data synchronization.

- I/O Strategy Execution: Developed strategies  for handling NFC synchronization and Home View data loading through asynchronous threads to prevent UI blocking.

- Background and Task Management: Implemented multi-threading  for managing image attachments and utilized Work Manager for scheduled reminders, ensuring efficient background execution and resource management

The following functions are covered using concurrency: 

- Sync pets, and vaccines CRUD operations made  offline: for this functionality we used nested coroutines in which there is a thread to synchronize the pets and vaccines information that was changed when the application was offline. This thread controls that the user doesn't notice the change, but ensures that the data is properly uploaded to the database. the nested coroutines are used to make the proccess faster as some of the update processes can be made at the same time so the syncing process is as fast as possible. 


- Sync user CRUD operations made  offline:for this functionality a coroutine with IO dispatcher was created. This coroutine is in charge of checking if there are any pending changes for the user made while the application was offline. If there are changes then it uses the thread to upload the changes to the database. For the user it is only allowed to change the user name and phone, the email update is not available as it requires a Firebase connection.

- Notifications: The notifications function uses a worker which periodically checks if there are new events or alerts that the user should be aware of. To do this, it uses a coroutine with a Input/Ouput dispatcher configured to fecth the updates of new alerts or events. 

- Save files: This functionality uses a coroutine in which if the user is online, it creates a request on main thread to upload to firebase. If it is offline, it uses a coroutine to save the files on local storage and cache so they are uploaded when the connection is restored. 

- Home page refresh: previously the home page took a lot of time to load, to fix this we used a coroutine which is in charge of fetching the information for the home page. After this, the main thread uses this information to load the screen which results in a reduced time of execution and combines 2 threads. One thread with and input output dispatcher which fetches the information and the main thread which loads everything. 

In addition to the multi-threading functionalities implemented in Sprint 3, during this Sprint we expanded their use to support the following features:

- Loading documents as background tasks for medicine creation
- Synchronizing newly created medicines
- Using a default dispatcher to calculate the distance walked by the user during live exercise tracking and to render the trajectory on the map
- Creating notifications to track and time the user’s exercise sessions
- Synchronizing pets reported as lost or found
- Loading images of lost pets using asynchronous methods

### Local Storage

**Flutter**

The local storage strategies used in the flutter app were:

- Local DB: The app uses a local SQLite database through sqflite to persist structured offline data. This is where the app stores records that need to behave like real application data, such as users, pets, events, vaccines, vaccination relations, medicines, exercise sessions, lost pets reports and the sync queue used to retry pending operations when the device comes back online. It also keeps app metadata there, which helps the app remember internal state across sessions.

- Shared Preferences: The app uses SharedPreferences for small pieces of simple key-value data that do not need a full database. In this project, it is mainly used to save user preferences such as the selected theme and whether notifications are enabled. It is also used to cache file path references for locally stored assets, so the app can quickly recover them without downloading or recreating the files every time. This is a lightweight solution for settings and shortcuts, not for large or complex data.

- App-specific files: The app stores downloaded or generated files in the device’s application support directory, inside an app_specific folder. This is used for local copies of assets, attachments, and other files that should remain available across app launches but do not belong in the public storage area. After saving a file, the app records its path in SharedPreferences so it can find the file again later. This approach combines durable file storage with fast lookup, which is useful for offline access and reusable media.

**Kotlin**

The local storage strategies used were:

- Relational and Preference Data: Demonstrated the ability to implement strategies for managing local storage  by utilizing RoomDB for structured entities like Pets and Vaccines, while using SharedPreferences for theme settings and local file systems for profile imagery.

- Persistent Reminders and State: Applied strategies for managing local storage  through RoomDB for tracking events and reminders, alongside DataStore and SharedPreferences to manage app-wide configurations and persistent states.

- File Handling and Cached Insights: Fulfilled the requirement to implement strategies for managing local storage  by storing event and vaccine attachments as local files, leveraging Hive or Redis for efficient data access, and caching smart recommendations locally for immediate user feedback.

More precisely these are the strategies used for local storage:

- Relational database: used for pets, vaccines, users and events. This included the creation of entities, DAOs, a mapper to unifiy the data for the database, and use in the repositories to keep the data updated. 

- Files: used for storing the photos created on offline mode. 

- Shared preferences and DataStore: the preferences of the user regarding notifications and theme configuration are stored on shared preferences. This allows the application to keep this data on a key value format which makes it easier to access and use. 

Moreover, the new features implemented allowed us to use local storage strategies on this sprint for saving the information of Medications, Lost Pets and Exercise tracker functions on DB room. This allowed us to have a backup of information that is helpful for maintaining the functionalities of the app, even if it is offline. 

### Eventual Connectivity

**Flutter**

The eventual connectivy strategies used where:

- Data fetching strategy (Expiration policy): On the first request, it fetches data from the server and stores the response in memory cache. After that, it serves the cached data as long as the TTL for that feature has not expired. Once the TTL is over, the next request refreshes the data from the server and updates the cache. If the network request fails, the app falls back to the last valid cached response, so the user still sees data instead of an error whenever a usable cache exists.
- Cache then network: The app first checks the in-memory cache and serves that data while it is still valid according to the TTL. When the cache expires, it refreshes the data from the network and updates the cache. If the network request fails, the app falls back to the generic offline strategy, which is the local database.
- Offline option for features: After authentication (that requires internet), all features remain available offline, using local storage, cached responses, and queued sync operations.

**Kotlin**

The eventual connectivy strategies used where:

- Protected Views & Resource Access: We established "Protected Views" across core modules—including Pets, Vaccines, Events, NFC, and User Profiles—ensuring that the interface remains functional and informative even without an active connection.

- On-Demand Fetching (Pull Strategy): To optimize data usage and ensure the user has control over synchronization, we utilized pull-based fetching strategies, where data is retrieved or refreshed upon explicit user demand.

The new views that are protected on this sprint include: medications, lost pets, report lost pet, exercise tracker. To ensure that the application is consistent, these features also use a on-demand fetching strategy. 

### Caching

**Flutter**

The caching strategies used were:
- LRU cache: The app uses an in-memory LRU-style cache through ResponseCacheService. It stores recent API responses in a LinkedHashMap, and every time an entry is read it gets moved to the most recent position. When a new item is added, the cache automatically removes the oldest entries if it grows beyond 100 items. This is useful for frequently requested data because it reduces repeated network calls while keeping memory usage controlled.

- Image cache: The app uses a shared image cache manager through AppImageCacheManager. It is configured with a stale period of 7 days and a maximum of 200 cached objects, so downloaded images can be reused across screens instead of being fetched again every time. This cache is used by image widgets and providers across the app, which improves scrolling performance and reduces network usage for profile photos, pet images, and other remote assets.

**Kotlin**

The caching strategies used were:

- LRU Cache: We implemented an LRU Cache to manage application state and entity information. This strategy ensures that the most relevant data remains in memory while automatically evicting the least accessed items when reaching defined memory thresholds.


- By integrating Picasso and Coil, we implemented automated strategies for image caching. These tools were configured to handle background image compression and dual-layer caching (disk and memory), significantly reducing data consumption and improving the visual loading speed of pet profiles and event attachments. 

The LRU Cache is used on:
* User cache: to allow for a faster retrieval of data the user main data including name, email and phone is stored on a LRU structure configured with timeout to avoid blocking other operations. When getUser() is called, the cache is checked first. If the user exists there, it’s returned immediately. If not, the app falls back to the database or API, then stores the result in the LRU cache for future access.

* Vaccine catalog cache: this allows to retrieve the vaccine catalog quickly. As this information is crucial to add vaccines and doesn't change constantly it is a good strategy to have this information in cache as it is called everytime a vaccine is created. 

* Events cache: this allows to retrieve the event quickly, to reduce latency in the connection. This allows for a better user experience as it decreases waiting times to read the event of a pet.

Picasso and Coil are used for efficient image loading and caching within the application. Both libraries handle image downloading, memory and disk caching, and automatic image transformations such as resizing and compression. 

Additionally, we use caching strategies for medicines, lost pets and exercise tracking. This allows the user for a better experience as the data is faster and acts as a fallback when there is no internet connection. 

## Ethics Video
[Ethics Video](https://uniandes-my.sharepoint.com/:v:/g/personal/ma_angulom1_uniandes_edu_co/IQDUH6VQXOtaSLfxkWpY7a1IAek-wg93oZ91QQgfLpTkyYQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cKTlqY)