# Traveling Salesperson Problem — Algorithm Analysis & Comparison

<p align="center">
  <strong>Implementation, analysis, and comparison of multiple algorithms for the Traveling Salesperson Problem (TSP), featuring a custom recursive quadrant-based heuristic.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Problem-TSP-blue" />
  <img src="https://img.shields.io/badge/Custom%20Algorithm-Recursive%20Quadrant--Based-success" />
  <img src="https://img.shields.io/badge/Project-Academic-orange" />
</p>

---

# فارسی

## معرفی پروژه

این پروژه با هدف پیاده‌سازی، بررسی و مقایسه‌ی چند رویکرد الگوریتمی برای حل مسئله‌ی **فروشنده دوره‌گرد (Traveling Salesperson Problem — TSP)** توسعه داده شده است.

در مسئله‌ی TSP، مجموعه‌ای از شهرها و فاصله‌ی میان آن‌ها در اختیار داریم. هدف پیدا کردن کوتاه‌ترین مسیر ممکن است که از یک شهر شروع شود، تمام شهرهای دیگر را دقیقاً یک‌بار ملاقات کند و در نهایت به شهر مبدأ بازگردد.

در این پروژه، علاوه بر پیاده‌سازی الگوریتم‌های شناخته‌شده، یک روش ابتکاری اختصاصی با نام **Recursive Quadrant-Based Heuristic** نیز طراحی شده است. این الگوریتم با استفاده از تقسیم‌بندی هندسی نقاط و حل بازگشتی زیرمسئله‌ها تلاش می‌کند مسیر مناسبی برای مسئله‌ی TSP تولید کند.

تمرکز پروژه بر بررسی تفاوت رویکردهای الگوریتمی، مقایسه‌ی زمان اجرا و ارزیابی کیفیت مسیرهای تولیدشده است.

## الگوریتم اختصاصی: Recursive Quadrant-Based Heuristic

<badge color="success">Custom Algorithm</badge>

این الگوریتم با هدف استفاده از ساختار هندسی نقاط برای ساده‌سازی مسئله‌ی TSP طراحی شده است.

ایده‌ی اصلی آن، تقسیم فضای مختصات به چهار ناحیه و حل بازگشتی مسئله در هر ناحیه است. به‌جای بررسی مستقیم تمام مسیرهای ممکن برای کل نقاط، مسئله به زیرمسئله‌های کوچک‌تر تقسیم می‌شود و سپس مسیرهای حاصل با استفاده از نقاط اتصال ترکیب می‌شوند.

### مراحل الگوریتم

1. **Coordinate Representation**

   نقاط مسئله در فضای مختصات نمایش داده می‌شوند تا بتوان از موقعیت هندسی آن‌ها برای تقسیم‌بندی استفاده کرد.

2. **Quadrant Partitioning**

   با محاسبه‌ی میانه‌ی مختصات X و Y، فضای نقاط به چهار ناحیه تقسیم می‌شود.

3. **Inter-Region Connections**

   نقاط اتصال میان نواحی مختلف با بررسی فاصله‌ی نقاط انتخاب می‌شوند تا امکان ترکیب مسیرهای محلی فراهم شود.

4. **Recursive Subdivision**

   هر ناحیه به‌صورت بازگشتی با همان منطق حل می‌شود. این فرآیند تا رسیدن به اندازه‌ی مشخصی از مسئله ادامه پیدا می‌کند.

5. **Local Optimization**

   برای زیرمسئله‌های کوچک، از بررسی حالت‌های ممکن برای انتخاب مسیر مناسب استفاده می‌شود.

6. **Route Construction**

   مسیرهای محلی با استفاده از نقاط اتصال ترکیب می‌شوند تا مسیر نهایی ساخته شود.

### ویژگی‌های طراحی

- استفاده از تقسیم‌بندی هندسی بر اساس میانه‌ی مختصات
- تقسیم مسئله به چهار ناحیه
- استفاده از ساختار بازگشتی برای حل زیرمسئله‌ها
- انتخاب نقاط اتصال بین نواحی
- استفاده از جست‌وجوی کامل برای زیرمسئله‌های کوچک
- تلاش برای کاهش فضای جست‌وجو در ورودی‌های بزرگ‌تر

> این الگوریتم یک روش ابتکاری (Heuristic) است و تضمینی برای یافتن جواب بهینه‌ی سراسری ندارد. عملکرد و پیچیدگی زمانی آن باید با آزمایش‌های مستقل ارزیابی شود.

## سایر الگوریتم‌های پیاده‌سازی‌شده

برای مقایسه‌ی روش اختصاصی با رویکردهای دیگر، چند الگوریتم شناخته‌شده نیز در پروژه پیاده‌سازی شده‌اند.

| الگوریتم | نوع | رویکرد |
|---|---|---|
| Brute Force | Exact | بررسی تمام جایگشت‌های ممکن |
| Dynamic Programming | Exact | استفاده از برنامه‌نویسی پویا |
| Held–Karp | Exact | برنامه‌نویسی پویا مبتنی بر زیرمجموعه‌ها |
| Nearest Neighbor | Heuristic | انتخاب نزدیک‌ترین شهر بازدیدنشده |
| Recursive Quadrant-Based Heuristic | Custom Heuristic | تقسیم هندسی و حل بازگشتی |
| X-Based | Experimental | روش ابتکاری مبتنی بر مختصات |

## قابلیت‌های پروژه

- پیاده‌سازی چند رویکرد متفاوت برای حل مسئله‌ی TSP
- طراحی و پیاده‌سازی یک الگوریتم ابتکاری اختصاصی
- تقسیم‌بندی هندسی نقاط و حل بازگشتی زیرمسئله‌ها
- تولید خودکار داده‌های آزمایشی
- تولید ماتریس‌های فاصله و داده‌های مبتنی بر مختصات
- اجرای الگوریتم‌ها روی نمونه‌های آزمایشی
- اندازه‌گیری زمان اجرای الگوریتم‌ها
- محاسبه‌ی طول مسیرهای تولیدشده
- مقایسه‌ی عملکرد الگوریتم‌ها بر اساس معیارهای مشترک

## ساختار پروژه

```text
Algo_mini_project/
│
├── main.py
│
├── tspDivideAndCounqure.py
├── bruteForce.py
├── heldKarp.py
├── NN.py
├── coordinatesAlgorithms.py
│
├── functions.py
├── functoins.py
│
├── makeRandomTestCases.py
└── test.py
```

### توضیح فایل‌ها

| فایل | توضیح |
|---|---|
| `main.py` | نقطه‌ی ورود برنامه و مدیریت اجرای آزمایش‌ها |
| `tspDivideAndCounqure.py` | پیاده‌سازی الگوریتم اختصاصی Recursive Quadrant-Based Heuristic |
| `bruteForce.py` | پیاده‌سازی روش Brute Force و روش مبتنی بر Dynamic Programming |
| `heldKarp.py` | پیاده‌سازی الگوریتم Held–Karp |
| `NN.py` | پیاده‌سازی الگوریتم Nearest Neighbor |
| `coordinatesAlgorithms.py` | روش‌های ابتکاری مبتنی بر مختصات |
| `functions.py` | توابع مشترک موردنیاز الگوریتم‌ها |
| `makeRandomTestCases.py` | تولید داده‌های آزمایشی |
| `test.py` | کدهای آزمایشی |

## نحوه اجرا

### پیش‌نیازها

- Python 3
- کتابخانه‌های استاندارد Python

### دریافت پروژه

```bash
git clone https://github.com/plutron/Algo_mini_project.git
cd Algo_mini_project
```

### اجرای برنامه

```bash
python main.py
```

در تنظیمات فعلی برنامه، مجموعه‌ای از نمونه‌های آزمایشی تولید می‌شود و الگوریتم‌های تعریف‌شده روی آن‌ها اجرا می‌شوند.

## معیارهای ارزیابی

برای مقایسه‌ی الگوریتم‌ها از دو معیار اصلی استفاده می‌شود:

**1. Execution Time**

مدت‌زمان موردنیاز برای اجرای الگوریتم و تولید مسیر.

**2. Total Route Distance**

مجموع فاصله‌ی طی‌شده در مسیر نهایی. این معیار برای بررسی کیفیت جواب تولیدشده استفاده می‌شود.

در مقایسه‌ی منصفانه، تمام الگوریتم‌ها باید روی ورودی‌های یکسان اجرا شوند و محدودیت‌های هر روش نیز در نظر گرفته شود.

## محدودیت‌ها

- الگوریتم‌های دقیق مانند Brute Force و Held–Karp با افزایش تعداد شهرها هزینه‌ی محاسباتی زیادی دارند.
- الگوریتم‌های ابتکاری لزوماً جواب بهینه را تولید نمی‌کنند.
- Recursive Quadrant-Based Heuristic به‌عنوان یک روش ابتکاری نیازمند ارزیابی تجربی برای تعیین کیفیت و مقیاس‌پذیری است.
- نتایج زمان اجرا به سخت‌افزار، اندازه‌ی ورودی و شرایط اجرای برنامه وابسته هستند.

## اهداف آموزشی و فنی

این پروژه فرصتی برای بررسی عملی موضوعات زیر فراهم می‌کند:

- طراحی و تحلیل الگوریتم‌ها
- پیچیدگی زمانی و محاسباتی
- برنامه‌نویسی پویا
- الگوریتم‌های بازگشتی
- روش‌های ابتکاری و بهینه‌سازی
- تقسیم مسئله به زیرمسئله‌ها
- طراحی الگوریتم اختصاصی
- ارزیابی تجربی و مقایسه‌ی عملکرد

---

# English

## Overview

This project focuses on the implementation, analysis, and comparison of different algorithmic approaches to the **Traveling Salesperson Problem (TSP)**.

Given a set of cities and the distances between them, the objective is to find a minimum-cost tour that visits every city exactly once and returns to the starting city.

Alongside several established algorithms, this project introduces a custom heuristic named **Recursive Quadrant-Based Heuristic**. It uses geometric partitioning and recursive subdivision to break the original problem into smaller subproblems and construct a complete route.

The project explores algorithm design, computational complexity, runtime performance, and solution quality.

## Custom Algorithm: Recursive Quadrant-Based Heuristic

<badge color="success">Designed for this project</badge>

The Recursive Quadrant-Based Heuristic is a custom approach designed to exploit the geometric structure of coordinate-based TSP instances.

Its central idea is to partition the coordinate space into four regions and recursively solve smaller subproblems. Connections between regions are then used to combine local routes into a complete tour.

### Algorithm Workflow

1. **Coordinate Representation**

   Represent the input points in a coordinate space to enable geometric partitioning.

2. **Quadrant Partitioning**

   Calculate the median values of the X and Y coordinates and divide the points into four quadrants.

3. **Inter-Region Connections**

   Identify connection points between different regions by evaluating distances between candidate points.

4. **Recursive Subdivision**

   Apply the same partitioning strategy recursively to each region, reducing the size of individual subproblems.

5. **Local Optimization**

   Use exhaustive search to find suitable routes for sufficiently small subproblems.

6. **Route Construction**

   Combine the resulting local routes through selected connection points to construct the final tour.

### Design Characteristics

- Median-based geometric partitioning
- Four-quadrant subdivision
- Recursive problem decomposition
- Inter-region connection selection
- Exhaustive search for small subproblems
- Heuristic route construction for larger instances

> This is a heuristic algorithm and does not guarantee a globally optimal TSP solution. Its computational complexity and practical performance require independent experimental evaluation.

## Other Implemented Algorithms

Several established approaches are included to provide a basis for comparison.

| Algorithm | Category | Approach |
|---|---|---|
| Brute Force | Exact | Exhaustive permutation search |
| Dynamic Programming | Exact | Dynamic programming |
| Held–Karp | Exact | Subset-based dynamic programming |
| Nearest Neighbor | Heuristic | Greedy nearest-city selection |
| Recursive Quadrant-Based Heuristic | Custom Heuristic | Geometric partitioning and recursion |
| X-Based | Experimental | Coordinate-based heuristic |

## Key Features

- Multiple TSP algorithm implementations
- A custom recursive quadrant-based heuristic
- Geometric partitioning of coordinate-based points
- Recursive subproblem solving
- Automatic test-case generation
- Random distance matrix generation
- Execution-time measurement
- Route-distance calculation
- Comparative algorithm evaluation

## Project Structure

```text
Algo_mini_project/
│
├── main.py
│
├── tspDivideAndCounqure.py
├── bruteForce.py
├── heldKarp.py
├── NN.py
├── coordinatesAlgorithms.py
│
├── functions.py
├── functoins.py
│
├── makeRandomTestCases.py
└── test.py
```

### Main Components

| File | Description |
|---|---|
| `main.py` | Main entry point and experiment execution |
| `tspDivideAndCounqure.py` | Custom Recursive Quadrant-Based Heuristic |
| `bruteForce.py` | Brute Force and Dynamic Programming implementations |
| `heldKarp.py` | Held–Karp algorithm |
| `NN.py` | Nearest Neighbor heuristic |
| `coordinatesAlgorithms.py` | Coordinate-based experimental approaches |
| `functions.py` | Shared utility functions |
| `makeRandomTestCases.py` | Test-case generation |
| `test.py` | Testing-related code |

## Getting Started

### Requirements

- Python 3
- Python standard library

### Clone the Repository

```bash
git clone https://github.com/plutron/Algo_mini_project.git
cd Algo_mini_project
```

### Run

```bash
python main.py
```

The main program generates test instances and executes the configured algorithms for comparison.

## Evaluation Metrics

The algorithms are evaluated using two primary metrics:

**1. Execution Time**

The time required by an algorithm to generate a route.

**2. Total Route Distance**

The sum of the distances along the generated tour, used to evaluate solution quality.

For a fair comparison, algorithms should be evaluated using identical input instances and consistent experimental conditions.

## Limitations

- Exact algorithms such as Brute Force and Held–Karp become computationally expensive as the number of cities increases.
- Heuristic algorithms do not necessarily guarantee optimal solutions.
- The Recursive Quadrant-Based Heuristic requires further experimental evaluation to establish its practical performance and scalability.
- Runtime measurements depend on hardware, input size, and execution conditions.

## Technical Concepts

This project provides practical experience with:

- Algorithm design and analysis
- Computational complexity
- Dynamic programming
- Recursive algorithms
- Heuristic optimization
- Geometric partitioning
- Divide and conquer
- Experimental performance evaluation

---

## Author

**plutron**

GitHub: [github.com/plutron](https://github.com/plutron)

---

<p align="center">
  <strong>Academic Project — Traveling Salesperson Problem</strong>
</p>
