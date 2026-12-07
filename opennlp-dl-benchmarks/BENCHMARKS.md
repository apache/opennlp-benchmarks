<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Embedding Benchmarks

`SentenceVectorsDLBenchmark` times `SentenceVectorsDL` on real models: `embedEach` calls
`embed` once per text, `embedAll` makes one call. A call holds `callSize` texts of 4 to 40
words, drawn with a fixed seed, so tokenized lengths are mixed as in natural text.

## Models

Each model is a directory with `model.onnx` and `vocab.txt` under `~/.opennlp/onnx` (set
another root with `-p modelRoot=<dir>`). By default the benchmark runs a small and a large
embedding dimension:

| `model`            | Dimension | Layers |
|--------------------|-----------|--------|
| `all-MiniLM-L6-v2` | 384       | 6      |
| `e5-large-v2`      | 1024      | 24     |

Export them as shown in the
[opennlp-dl README](https://github.com/apache/opennlp/blob/main/opennlp-core/opennlp-ml/opennlp-dl/README.md#sentencevectors), with `model_id` set to
`sentence-transformers/all-MiniLM-L6-v2` and `intfloat/e5-large-v2`. Pick other models with
`-p model=<dir>,<dir>`.

## Building and running

The benchmark uses `InferenceOptions.setMaxConcurrentInferences` and `setIntraOpNumThreads`,
which [apache/opennlp#1472](https://github.com/apache/opennlp/pull/1472) adds and no release has
yet. Until a release has them, it builds only with the `dl` profile against a snapshot that
includes that pull request (see the [README](../README.md#building)):

```bash
./mvnw package -Pdl -Dopennlp.version=3.0.1-SNAPSHOT

java -jar opennlp-dl-benchmarks/target/benchmarks.jar SentenceVectorsDLBenchmark \
    -prof gc -prof opennlp.dl.vectors.NativeMemoryProfiler
```

opennlp-dl-gpu supports NVIDIA GPUs on linux-x64 and win-x64 only. On macOS, use opennlp-dl.
For CUDA, put `onnxruntime_gpu` of the same version as the bundled `onnxruntime` ahead of
`benchmarks.jar` on the class path, put the CUDA and cuDNN libraries that release needs on
`LD_LIBRARY_PATH`, and add `-p device=gpu`:

```bash
java -cp onnxruntime_gpu-<version>.jar:opennlp-dl-benchmarks/target/benchmarks.jar \
    org.openjdk.jmh.Main SentenceVectorsDLBenchmark -p device=gpu
```

The defaults use three 30-second warmup iterations and five 60-second measurement iterations.
Large configurations can take about 10 seconds per operation, so short iterations provide too
few samples to estimate tail latency. Check the sample count before reporting percentiles and
increase `-r` and `-i` as needed. For large calls where individual timings are sufficient, use
single-shot mode, for example:

```bash
java -jar opennlp-dl-benchmarks/target/benchmarks.jar 'SentenceVectorsDLBenchmark.embedAll' \
    -p model=e5-large-v2 -p callSize=128 -t 8 -bm ss -wi 3 -i 20
```

Single-shot mode measures one call per thread per iteration. Report these as individual-call
measurements; a small sample does not establish a reliable p99.

## What it reports

| Result                    | Mode     | Meaning                                                   |
|---------------------------|----------|-----------------------------------------------------------|
| `embedAll`, `embedEach`   | `avgt`   | Average time per call                                     |
| `:texts`, `:tokens`       | `avgt`   | Time per text and per token position; invert for texts/s and tokens/s |
| `:p0.50` to `:p1.00`      | `sample` | Latency percentiles per call                              |
| `:gc.alloc.rate.norm`     | both     | Heap bytes allocated per call (`-prof gc`)                |
| `:direct.used`, `:direct.count` | both | Direct buffers held at the end of an iteration       |
| `:rss`                    | both     | Resident set size on Linux, which includes ONNX Runtime's native memory |

The memory results come from `-prof opennlp.dl.vectors.NativeMemoryProfiler`. A session runs
up to `InferenceOptions.setMaxConcurrentInferences` inferences at once, by default one per
available processor, and keeps one direct buffer per running inference until it is closed. A
caller beyond the limit waits. The instance retains at most that many reusable buffers; the
profiler's JVM-wide counts also include other buffers and replaced buffers awaiting collection.
After each slot has grown to fit the workload, calls reuse its direct memory.
Set the limit with `-p maxConcurrentInferences=<n>`. To check
that no direct memory piles up when explicit garbage collections are disabled, add
`-jvmArgsAppend "-XX:+DisableExplicitGC -XX:MaxDirectMemorySize=128m"`.

The default concurrency limit follows processor count, not available direct memory. At 16384
token positions and 1024 dimensions, each buffer needs about 67 MB; 64 concurrent inferences
can retain about 4 GiB until close. Choose an explicit limit that fits `MaxDirectMemorySize`,
with headroom for other buffers and for old and new buffers while a slot grows.

## Comparable CPU times

ONNX Runtime uses one intra-op thread per physical core by default, so CPU times move with the
machine's core count and load. The benchmark fixes the session to 4 intra-op threads through
`InferenceOptions`, so comparisons use the same intra-op thread setting. Hardware and background
load still affect timing. For lower noise, pin the JVM
to dedicated cores with `taskset`, for example `taskset -c 0-3 java ...` on Linux, and run
nothing else on them.

## Results

Results are not kept in this repository. The [Jenkins job](../README.md#running-on-apache-jenkins)
archives the JMH JSON of each run as a build artifact. When comparing runs, use the same agent,
the same JMH options, and the same models, and report the JMH error with each score.
