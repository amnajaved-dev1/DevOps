# Lab 13: Jenkins Pipeline as Code — Maven Builds, Parameters, and Groovy Scripts

- **Student:** Amna Javed
- **GitHub Username:** `amnajaved-dev1`
- **Submission Repository:** [DevOps](https://github.com/amnajaved-dev1/DevOps/tree/main) (`Labs/Lab13`)
- **Application Repository:** [java-maven-app](https://github.com/amnajaved-dev1/java-maven-app) (branch: `jenkins-jobs`)
- **Screenshot Directory:** `Labs/Lab13/screenshots/`

## Overview

This lab covers Declarative Jenkins Pipelines stored in Git (`Jenkinsfile`), `post` actions on success and failure, conditional stage execution (`when`), environment variables and credential bindings (`credentials()` and `withCredentials`), Maven packaging (`mvn package`), parameterized builds, and loading an external Groovy helper (`script.groovy`).

## Directory Structure

```text
DevOps/
└── Labs/
    └── Lab13/
        ├── README.md
        ├── Lab13_Solution.pdf
        ├── assets/
        └── screenshots/
            ├── task1_pipeline_script_sandbox.png
            ├── task1_pipeline_scm_config.png
            ├── task1_missing_jenkinsfile.png
            ├── task1_jenkinsfile_on_github.png
            ├── task1_pipeline_success.png
            ├── task2_post_success.png
            ├── task2_post_failure.png
            ├── task3_test_branch_condition.png
            ├── task3_build_even.png
            ├── task3_build_odd.png
            ├── task4_version_console.png
            ├── task4_environment_credentials_console.png
            ├── task4_with_credentials_console.png
            ├── task5_maven_tool_config.png
            ├── task5_maven_package_console.png
            ├── task6_build_parameters.png
            ├── task6_tests_enabled_console.png
            ├── task6_tests_skipped_console.png
            └── task7_groovy_pipeline_console.png

       Tasks Completed
Task 1 — Pipeline from Git: Created my-pipeline, tested the Hello World sample with Groovy Sandbox enabled, configured SCM for */jenkins-jobs, observed the missing-Jenkinsfile failure, committed Jenkinsfile, and verified a successful run.

Task 2 — Post Actions: Added always, success, and failure post blocks and verified both a passing build and a forced Test failure (with Deploy skipped).

Task 3 — Conditional Stages: Tested when expressions using env.BRANCH_NAME and even/odd env.BUILD_NUMBER checks, then cleaned up the temporary conditions.

Task 4 — Environment Variables & Credentials: Printed NEW_VERSION and compared pipeline-level credential binding against scoped withCredentials masking.

Task 5 — Maven Packaging: Removed Task 4 credential/version snippets, configured the Maven tool in Jenkins, and ran mvn package in Build.

Task 6 — Build Parameters: Added ENVIRONMENT, VERSION, and EXEC_TESTS parameters and verified builds with tests enabled and skipped.

Task 7 — External Groovy Script: Added script.groovy on jenkins-jobs, loaded it in init via gv = load "script.groovy", and invoked buildApp(), testApp(), and deployApp().     
