The shard jar can be obtained by:
* Grabbing one from the [releases page](https://github.com/philwantsfish/shard/releases)
* Building the jar locally

# Build instructions

Requirements:
* Install the JDK
* Install Scala
* Install sbt

Building:

1. Get the code `git clone https://github.com/philwantsfish/shard.git`
2. Run the build tool `sbt assembly` 
3. The jar will be under the `target` directory

sbt will download the dependencies, compile the code, and put it all in a fat jar. 