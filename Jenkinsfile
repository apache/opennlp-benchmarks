// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements. See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License. You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

// Runs the benchmarks of one module against an OpenNLP release, a snapshot of main, or a
// branch of apache/opennlp. A successful build archives the JMH results as JSON, with a
// provenance file that records what was measured. See README.md.

// Shell setup shared by every step. Each build writes into results/<build number> and resolves
// dependencies into a Maven repository that the build starts empty, so neither results nor
// artifacts of an earlier build can be mixed into this one.
def common = '''
  set -eu
  RESULTS="$WORKSPACE/results/$BUILD_NUMBER"
  PROVENANCE="$RESULTS/provenance.txt"
  MAVEN_REPO="$WORKSPACE/.m2/repository"
  BRANCH=$(printf '%s' "$OPENNLP_BRANCH" | tr -d '[:space:]')
  PROFILE=""
  if [ "$MODULE" = "opennlp-dl-benchmarks" ]; then
    PROFILE="-Pdl"
  fi
  SNAPSHOTS=""
  if [ "$USE_SNAPSHOTS" = "true" ]; then
    SNAPSHOTS="-Dapache.snapshots"
  fi
  mvn_run() {
    ./mvnw -B -ntp -Dmaven.repo.local="$MAVEN_REPO" "$@"
  }
'''

pipeline {
  agent {
    label 'ubuntu'
  }

  tools {
    jdk 'jdk_21_latest'
  }

  options {
    // A full run of a module takes hours. One run at a time keeps the agent quiet.
    timeout(time: 24, unit: 'HOURS')
    buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '30'))
    disableConcurrentBuilds()
  }

  parameters {
    string(name: 'OPENNLP_VERSION', defaultValue: '3.0.0',
        description: 'OpenNLP version to benchmark: a release, or a snapshot such as 3.0.1-SNAPSHOT.')
    booleanParam(name: 'USE_SNAPSHOTS', defaultValue: false,
        description: 'Resolve OPENNLP_VERSION from the Apache snapshot repository (-Dapache.snapshots). Not with OPENNLP_BRANCH.')
    string(name: 'OPENNLP_BRANCH', defaultValue: '',
        description: 'Optional branch of apache/opennlp to install first. Set OPENNLP_VERSION to the version in its pom.xml.')
    choice(name: 'MODULE', choices: ['opennlp-runtime-benchmarks', 'opennlp-dl-benchmarks'],
        description: 'Benchmark module. opennlp-dl-benchmarks builds with -Pdl and needs the models under ~/.opennlp/onnx on the agent, or -p modelRoot=<dir> in JMH_ARGS.')
    string(name: 'BENCHMARK_FILTER', defaultValue: '',
        description: 'Regular expression over benchmark names. Empty runs every benchmark of the module.')
    string(name: 'JMH_ARGS', defaultValue: '',
        description: 'Extra JMH options, for example -f 1 -wi 2 -i 3.')
  }

  stages {
    stage('Prepare') {
      steps {
        script {
          if (params.OPENNLP_BRANCH?.trim() && params.USE_SNAPSHOTS) {
            error('Set OPENNLP_BRANCH or USE_SNAPSHOTS, not both: a snapshot installed from a ' +
                'branch must not be mixed with snapshots from the Apache snapshot repository.')
          }
        }
        sh(common + '''
          rm -rf "$WORKSPACE/results" "$WORKSPACE/.m2" "$WORKSPACE/opennlp"
          mkdir -p "$RESULTS"
          {
            echo "opennlp-benchmarks commit: $(git -C "$WORKSPACE" rev-parse HEAD)"
            echo "OPENNLP_VERSION: $OPENNLP_VERSION"
            echo "USE_SNAPSHOTS: $USE_SNAPSHOTS"
            echo "OPENNLP_BRANCH: $BRANCH"
            echo "MODULE: $MODULE"
            echo "BENCHMARK_FILTER: $BENCHMARK_FILTER"
            echo "JMH_ARGS: $JMH_ARGS"
            echo "java -version:"
            java -version 2>&1
          } > "$PROVENANCE"
        ''')
      }
    }

    stage('Install OpenNLP branch') {
      when {
        expression { params.OPENNLP_BRANCH?.trim() }
      }
      steps {
        dir('opennlp') {
          git url: 'https://github.com/apache/opennlp.git', branch: params.OPENNLP_BRANCH.trim()
          sh(common + '''
            mvn_run -V install -DskipTests
            echo "OPENNLP_BRANCH commit: $(git rev-parse HEAD)" >> "$PROVENANCE"
          ''')
        }
      }
    }

    stage('Build') {
      steps {
        sh(common + '''
          mvn_run -V clean package -DskipTests $PROFILE $SNAPSHOTS \
              -Dopennlp.version="$OPENNLP_VERSION"
          mvn_run -q dependency:build-classpath -pl "$MODULE" $PROFILE $SNAPSHOTS \
              -Dopennlp.version="$OPENNLP_VERSION" -Dmdep.outputFile="$RESULTS/classpath.txt"

          tr ':' '\\n' < "$RESULTS/classpath.txt" | grep '/org/apache/opennlp/' \
              > "$RESULTS/opennlp-jars.txt" || true
          if [ ! -s "$RESULTS/opennlp-jars.txt" ]; then
            echo "No OpenNLP jar on the class path of $MODULE." >&2
            exit 1
          fi
          {
            echo "Resolved OpenNLP jars (sha512):"
            while read -r jar; do
              sha512sum "$jar"
            done < "$RESULTS/opennlp-jars.txt"
            echo "benchmarks.jar (sha512):"
            sha512sum "$MODULE/target/benchmarks.jar"
          } >> "$PROVENANCE"

          # A branch build must measure the jars built from the branch, never a snapshot of the
          # same version from a remote repository.
          if [ -n "$BRANCH" ]; then
            while read -r jar; do
              built=$(find "$WORKSPACE/opennlp" -path '*/target/*' -name "$(basename "$jar")" | head -n 1)
              if [ -z "$built" ] || ! cmp -s "$jar" "$built"; then
                echo "$jar is not the jar built from $BRANCH." >&2
                exit 1
              fi
            done < "$RESULTS/opennlp-jars.txt"
            echo "All resolved OpenNLP jars are the jars built from $BRANCH." >> "$PROVENANCE"
          fi
        ''')
      }
    }

    stage('Benchmark') {
      steps {
        sh(common + '''
          java -jar "$MODULE/target/benchmarks.jar" ${BENCHMARK_FILTER:+"$BENCHMARK_FILTER"} \
              $JMH_ARGS -rf json -rff "$RESULTS/jmh-$MODULE.json"
        ''')
      }
    }
  }

  post {
    // Only a complete run is archived. A failed build archives nothing.
    success {
      archiveArtifacts artifacts: "results/${env.BUILD_NUMBER}/**", fingerprint: true
    }
  }
}
