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

# Apache OpenNLP Benchmarks

[JMH](https://github.com/openjdk/jmh) benchmarks for [Apache OpenNLP](https://opennlp.apache.org/).
They build against a released OpenNLP version by default, and against a snapshot of
[main](https://github.com/apache/opennlp) to check a change for regressions.

| Module | Benchmarks |
|--------|------------|
| [`opennlp-runtime-benchmarks`](opennlp-runtime-benchmarks/BENCHMARKS.md) | Tokenizer, sentence detector, POS tagger, stemmers, beam search, and JVM string handling |
| [`opennlp-dl-benchmarks`](opennlp-dl-benchmarks/BENCHMARKS.md) | Sentence embeddings with ONNX Runtime on the CPU or a CUDA GPU; needs a snapshot with [apache/opennlp#1472](https://github.com/apache/opennlp/pull/1472) |

## Requirements

- JDK 21 or later.
- Maven, or the `./mvnw` wrapper in this repository.

## Building

Each module packages its benchmarks and the OpenNLP version under test into
`target/benchmarks.jar`.

```bash
./mvnw package
```

The OpenNLP version is the `opennlp.version` property in [pom.xml](pom.xml). To benchmark
another release, set it on the command line:

```bash
./mvnw package -Dopennlp.version=3.0.0
```

A snapshot can come from main or from any branch of apache/opennlp. The Apache snapshot
repository has the nightly snapshot of main; select it with `-Dapache.snapshots`:

```bash
./mvnw package -Dopennlp.version=3.0.1-SNAPSHOT -Dapache.snapshots
```

To benchmark a branch, for example one with a change under review, check it out, run
`./mvnw install -DskipTests` in that checkout, and build here with the version from its
`pom.xml`. Maven then takes the snapshot from the local repository:

```bash
./mvnw package -Dopennlp.version=3.0.1-SNAPSHOT
```

The embedding benchmarks in `opennlp-dl-benchmarks` use
`InferenceOptions.setMaxConcurrentInferences` and `setIntraOpNumThreads`, which
[apache/opennlp#1472](https://github.com/apache/opennlp/pull/1472) adds and no release has yet.
Until a release has them, the module builds only with the `dl` profile against a snapshot that
includes that pull request: from the Apache snapshot repository once it is merged into main, or
installed from its branch as above:

```bash
./mvnw package -Pdl -Dopennlp.version=3.0.1-SNAPSHOT
```

## Running

List the benchmarks of a module:

```bash
java -jar opennlp-runtime-benchmarks/target/benchmarks.jar -l
```

Run one benchmark class, or one method, by a regular expression over its name:

```bash
java -jar opennlp-runtime-benchmarks/target/benchmarks.jar TokenizerMEBenchmark
java -jar opennlp-runtime-benchmarks/target/benchmarks.jar 'POSTaggerMEBenchmark.sharedInstance'
```

`-h` lists the JMH options. Common ones are `-f` (forks), `-wi` and `-w` (warmup iterations
and their time), `-i` and `-r` (measurement iterations and their time), `-t` (threads), `-p`
(benchmark parameters), `-prof gc` (heap allocation), and `-rf json -rff <file>` (write the
results to a file). A quick check that a benchmark runs:

```bash
java -jar opennlp-runtime-benchmarks/target/benchmarks.jar TokenizerMEBenchmark \
    -f 1 -wi 1 -w 1s -i 1 -r 1s
```

To compare two versions, build and run the same benchmark with each `opennlp.version` on the
same machine, and compare the scores within JMH's error margins.

opennlp-dl-gpu supports NVIDIA GPUs on linux-x64 and win-x64 only. On macOS, use opennlp-dl.
See [the embedding benchmarks](opennlp-dl-benchmarks/BENCHMARKS.md) for running on a GPU.

## Continuous integration

- [Build](.github/workflows/build.yml) compiles and packages the benchmarks against the release
  in `pom.xml` on every push and pull request, and starts one benchmark with a single short
  iteration. It is the only check a pull request needs to pass.
- [Run benchmarks](.github/workflows/run-benchmarks.yml) is started by hand for a short,
  filtered run of one version, and keeps the JMH results as a workflow artifact.

Full benchmark runs take hours and need a quiet machine, so they run on Apache Jenkins and do not
gate merges.

## Running on Apache Jenkins

The [Jenkinsfile](Jenkinsfile) runs the benchmarks of one module on an `ubuntu` agent of
[ci-builds.apache.org](https://ci-builds.apache.org/) with JDK 21. The job is a pipeline job
created in the Jenkins UI that reads the Jenkinsfile from this repository. Its parameters:

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `OPENNLP_VERSION` | `3.0.0` | The OpenNLP version to benchmark, a release or a snapshot |
| `USE_SNAPSHOTS` | off | Resolve the version from the Apache snapshot repository; not with `OPENNLP_BRANCH` |
| `OPENNLP_BRANCH` | empty | A branch of apache/opennlp to install first; set `OPENNLP_VERSION` to the version in its `pom.xml` |
| `MODULE` | `opennlp-runtime-benchmarks` | The module to run; `opennlp-dl-benchmarks` builds with `-Pdl` |
| `BENCHMARK_FILTER` | empty | A regular expression over benchmark names; empty runs the whole module |
| `JMH_ARGS` | empty | Extra JMH options, for example `-f 1 -wi 2 -i 3` |

Each build starts with an empty Maven repository in its workspace and writes into
`results/<build number>`, so no artifact or result of an earlier build can be mixed in, and a
snapshot installed from a branch does not reach other jobs. A build with `OPENNLP_BRANCH` does not
use the Apache snapshot repository, and fails if an OpenNLP jar it resolved differs from the jar
built from the branch. Only a successful build archives its results:

- `jmh-<module>.json`, the JMH results.
- `provenance.txt`, the parameters, the commits of this repository and of the OpenNLP branch,
  `java -version`, and the SHA-512 checksums of the OpenNLP jars on the class path and of
  `benchmarks.jar`.
- `classpath.txt` and `opennlp-jars.txt`, the resolved class path of the module.

The embedding benchmarks need their models on the agent, under
`~/.opennlp/onnx` or a directory passed with `-p modelRoot=<dir>` in `JMH_ARGS` (see
[their documentation](opennlp-dl-benchmarks/BENCHMARKS.md#models)).

Compare the JSON of two versions only when both ran on the same agent, and check their
`provenance.txt` before comparing.

## Contributing

Report problems and propose benchmarks in the
[issues](https://github.com/apache/opennlp-benchmarks/issues). Questions about OpenNLP itself go
to the [OpenNLP discussions](https://github.com/apache/opennlp/discussions) or
[dev@opennlp.apache.org](mailto:dev@opennlp.apache.org).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
