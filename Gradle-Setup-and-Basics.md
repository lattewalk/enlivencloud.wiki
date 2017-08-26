[Gradle WebSite](https://gradle.org/install/)

## Installation Gradle
`> brew update && brew install gradle`
## Upgrade Gradle
`> brew upgrade gradle`
## Upgrade with the Gradle Wrapper
`> ./gradlew wrapper --gradle-version=4.1 --distribution-type=bin`

## Create Gradle Project
`>  gradle init --type java-application`  
`> gradlew build`  

### Create project root directory from scratch
`> mkdir myproject`  
`> cd myproject`  
`> touch build.gradle`  
`> gradle tasks`  
`> gradle wrapper //generate wrapper files from gradle project`  
### Create java application project from scratch


## Run Gradle CLIs
### CLI to run multiple tasks 
`> gradle task1 task2`

### CLI to exclude tasks
`> gradle task1 -x task2`

### CLI to continue running all tasks with failures
`> gradle task1 --continue`

### CLI to specify build file by -b, specify build dir by -p
`> gradle -q -b subdir/myproject.gradle hello`

`> gradle -q -p subdir hello`

### CLI enforce to rerun task instead of incremental
`> gradle --rerun-tasks task1`

### CLI to list info of project, tasks, dependency
`> gradle -q projects`

`> gradle -q tasks`

`> gradle -q dependencies`

### CLI to generate build profile
`> gradle task1 --profile`