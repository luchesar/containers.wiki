
# Rational
The sandbox aims at creating a lightweith environment as close to a real deployment environment as possible. It serves few purposes.
* Ease of evelopment
A person can check out any Exemplar and run it in a metter of seconds given the Exemplar is sandbox enabled (currently all the exemplars are)
* Ease of testing
Enables writing E2E functional tests and run them with a single Sbt command.

The sandbox is currently part of the development roundrip as well as part of the acceptace tests procesures both run on developers local machines and within the CI.

The sandbox is implemented as a configurable SBT plugin.

# What it does
The microservice architecture that we've adopted along with the external services the system uses create a rather complex set-up for a single application. In order to have a running and functional application we will need to start 5 or 6 process. We need to start the Exemplar which needs 4 to 6 microservices running. Some of the microservices depend on external services like the ordnance survey, brute force prevention, legacy services and so on. We've mocked all the external services in a single project 'Legacy stub services' which we need running as well. Each of the services is configured with the host and the port where it's dependency services are running on to glue the whole environment together. The whole procedure can become rather cumbersome and time consuming. Sandbox is automating all this into a single Sbt command.

The sandbox will start the Legacy stub services along with all the needed services before it starts the Exemplar webapp and will glue them togeather in to a single functionl unit very similar to the DEV environment we have.

On top of that the sandbox plugin provides few useful tasks.

# Sbt tasks provided by the sandbox plugin
* sandbox - runs the application sandbox imitating the DEV environment
* gatling - first starts the sandbox and then runs the Gatling based tests for the exemplar against it. * Gatling tests are optional and configurable (All the current Exemplars have gatling tests).
* cucumber - first starts the sandbox and then runs the Catling based functional tests for the exemplar against it. Cucumber tests are optional and configurable (All the current Exemplars have cucumber tests).
* accept - first starts the sandbox and then runs both Gatling and Cucumbet against it in parallel.
* acceptRemote - runs the Gatling and Cucumber tests against an Application running on a url defined by the -Dtest.url JVM system property.
* sandboxAsync - the same as the sandbox but doesn't block after the sandbox is started and alows other tasks to be executed after. Used in gatling, cucumber and accept tasks.

# Prerequisites Checks
The sandbox depends on few environment variables.
Sandbox uses a set of environment or JVM system variables. If those variables are not set the sandbox will not work and will report a problem.

the sandbox get's the configurations for the microservices from the secret repository in decrypted form. It will automatically decrypt them when running the services. In order to do that the sandbox needs to checkout the secret repo from a git location or to use a already checked out repository.
* SANDBOX_SECRET_REPO_GIT_URL - git url to check out the secret from. If you are using a git ssh please make sure you have imported your public key and you have permissions to clone from that url.
* SANDBOX_OFFLINE_SECRET_REPO_FOLDER - a local folder where the secret repository has already been checked out to use offline.
* DECRYPT_PASSWORD or GIT_SECRET_PASSPHRASE - these two env variables are equivalent. The later is supported for legacy reasons. This should be the pass phrase needed to decrypt the secrets. Setting either of them will work.
* The final prerequisite is the git executable. You need to have working git cmd client in you path before running the sandbox.

# Main method runner and predefined Tasks
The runner is just a function that figures out the classpath for a sbt project and runs a main method within this classpath. Running a main method within a project is coded in Runner.runScalaMain() and Runner.runJavaMain() which are passed to Runner.runProject(). 

There will be a completelly separate ClassLoader for each run which isolates the main methods being run 

The sandbox is based on versioned artifacts from our nexus repository. It will download any deps from the configured sbt repositories.

All the services the sandbox is running have their main method which is run within a certain classpath. The classpath is passed from outside as a Seq[Attributed[File]] which is exactly what we would get form fullClasspath.in(Runtime).in(someProject) sbt task.

For each microservice we want the sandbox to support we need to define a sbt Task. Those tasks are defined in the uk.gov.dvla.vehicles.sandbox.Tasks object.

Let's take a look at an example
```scala
val vehicleAndKeeperLookupClassPath = Def.taskDyn {fullClasspath.in(Runtime).in(vehicleAndKeeperLookupProject.value)}
val vehicleAndKeeperLookupClassDir = Def.settingDyn {classDirectory.in(Runtime).in(vehicleAndKeeperLookupProject.value)}
lazy val runVehicleAndKeeperLookup = Def.task {
  runProject(
    vehicleAndKeeperLookupClassPath.value,
    Some(ConfigDetails(
      secretRepoLocation((target in ThisProject).value),
      "ms/dev/vehicle-and-keeper-lookup.conf.enc",
      Some(ConfigOutput(
        new File(vehicleAndKeeperLookupClassDir.value, "vehicle-and-keeper-lookup.conf"),
        setServicePortAndLegacyServicesPort(
          vehicleAndKeeperLookupPort.value,
          "getVehicleAndKeeperDetails.baseurl",
          legacyServicesStubsPort.value
        )
      ))
    ))
  )
}
```

Here we should have defined the `vehicleAndKeeperLookupProject` setting within the Exemplar sandbox settings e.g.
```scala
lazy val vehicleAndKeeperLookupProject = vehicleAndKeeperLookup("0.15-SNAPSHOT").disablePlugins(PlayScala, SbtWeb)
```

In this case we are using the `vehicleAndKeeperLookup` function to define the project but we could have used any standard sbt way to define it.

If we want sbt to resolve all the dependences including transitive deps for that project and return us a list of the jar files paths we can do:
```
val vehicleAndKeeperLookupClassPath = Def.taskDyn {fullClasspath.in(Runtime).in(vehicleAndKeeperLookupProject.value)}
```
If sbt can't resolve any deps it will fail. 

# Asyncronosy vs Synchronous


# Services

# Ports

# Workflow