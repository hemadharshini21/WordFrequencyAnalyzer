# Multithreaded Word Frequency Analyzer

## 1. Project Overview

The Multithreaded Word Frequency Analyzer is a Java-based application that analyzes text files and calculates the frequency of each word.

It implements two approaches:
- Sequential word frequency analysis.
- Multithreaded word frequency analysis using Java ExecutorService.

The project compares both approaches to understand the performance benefits of multithreading when processing large text files.

## 2. Features

- Reads and processes multiple text files.
- Converts words to lowercase.
- Removes punctuation and special characters during tokenization.
- Calculates total word count and unique word count.
- Identifies the frequency of individual words.
- Supports sequential and multithreaded processing.
- Exports results into CSV files.
- Includes JUnit test cases to verify correctness.
- Measures execution time over three runs.

## 3. Technologies Used

- Programming Language: Java
- JDK: 25
- Build Tool: Apache Maven
- Testing Framework: JUnit 5
- Development Environment: Visual Studio Code
- Version Control: Git

## 4. Input Dataset

The application processes five public-domain books from Project Gutenberg:

1. Alice's Adventures in Wonderland
2. Dracula
3. Frankenstein
4. Moby-Dick
5. Pride and Prejudice

The cleaned text files are stored in the `books/cleaned/` directory.

## 5. Word Processing

The application:
1. Converts all text to lowercase.
2. Splits text using the regular expression `[^a-z]+`.
3. Ignores empty tokens.
4. Counts each word using Java HashMap.

Words are treated as alphabetic sequences containing English letters (a-z).

## 6. Implementation

### Sequential Processing

The sequential implementation processes each book one after another using a single execution flow.

Source file: `WordFrequencyAnalyzer.java`

### Multithreaded Processing

The multithreaded implementation uses Java ExecutorService with a fixed thread pool of five threads.

Each book is assigned to a separate task. The resulting word-frequency maps are combined to generate the final result.

Source file: `MultithreadedWordFrequencyAnalyzer.java`

## 7. Execution Instructions

### Step 1: Run Tests

```bash
mvn clean test
```

### Step 2: Compile the Project

```bash
mvn clean compile
```

### Step 3: Run Sequential Analyzer

```bash
java -cp target/classes WordFrequencyAnalyzer
```

### Step 4: Run Multithreaded Analyzer

```bash
java -cp target/classes MultithreadedWordFrequencyAnalyzer
```

If multiple Java versions are installed, ensure that the project is executed using JDK 25.

## 8. Output Files

The application generates:

- `word_frequencies_sequential.csv`
- `word_frequencies_multithreaded.csv`

Both CSV files contain two columns:

- Word
- Frequency

The results from both implementations are identical.

## 9. Test Results

JUnit testing was performed to verify:

- Total word count.
- Unique word count.
- Individual word frequencies.
- Word tokenization.
- Complete word-frequency comparison against expected CSV data.

**Test Summary:**

| Metric | Result |
|---|---:|
| Tests Run | 5 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Build Status | SUCCESS |

## 10. Performance Benchmark

Both implementations were executed three times using the same five input books.

| Run | Sequential (ms) | Multithreaded (ms) |
|---|---:|---:|
| Run 1 | 192.7910 | 143.3083 |
| Run 2 | 95.2139 | 52.6809 |
| Run 3 | 70.1131 | 40.8885 |
| **Average** | **119.3727** | **78.9592** |

### Performance Analysis

- Speedup: Approximately 1.51x.
- Execution time reduction: Approximately 33.85%.

The multithreaded implementation performed faster in this benchmark. Actual performance may vary depending on the system, JVM warm-up, and workload.

## 11. Project Structure

```text
WordFrequencyAnalyzer/
│
├── books/
│   ├── cleaned/
│   └── original text files
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── WordFrequencyAnalyzer.java
│   │   │   └── MultithreadedWordFrequencyAnalyzer.java
│   │   └── resources/
│   │
│   └── test/
│       ├── java/
│       │   └── WordFrequencyAnalyzerTest.java
│       └── resources/
│           └── expected_counts.csv
│
├── pom.xml
├── README.md
├── word_frequencies_sequential.csv
└── word_frequencies_multithreaded.csv
```

## 12. Conclusion

The project demonstrates how multithreading can improve the performance of text-processing applications.

Both implementations produce identical word-frequency results. The benchmark shows that the multithreaded approach reduced average execution time compared with sequential processing.

This project provides practical experience with Java collections, file handling, concurrency, ExecutorService, Maven, JUnit testing, and performance benchmarking.