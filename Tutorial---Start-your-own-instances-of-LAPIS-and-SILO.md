## Starting SILO and LAPIS yourself

Every LAPIS instance needs to be backed by a SILO instance, that acts as data source. SILO could be operated stand-alone. LAPIS is meant as a layer of convenience and abstraction around SILO.

We provide Docker images of SILO and LAPIS that are ready to use. We recommend using those Docker images, so in this tutorial, we will show you how to use them.

### Prerequisites

* You have [Docker](https://www.docker.com/) installed.

### Writing Configuration

Both LAPIS and SILO need to know which metadata is available in the dataset:

`~/lapisExample/config/databaseConfig.yaml`:
```
TODO
```

### Starting SILO

Download the example dataset from the [SILO repository](https://github.com/GenSpectrum/LAPIS-SILO/tree/main/testBaseData):
* pango_alias.txt
* reference_genome.txt
* small_metadata_set.tsv
* small_sequence_set.fasta

and put those files into the folder `~/lapisExample/data/`.

Now SILO needs to know where it can find those files. You have to provide a config for that. Note that you need to provide the paths where the files will be in the Docker container.

`~/lapisExample/config/siloConfig.yaml`:
```
inputDirectory: "/app/data/"
outputDirectory: "/app/output/"
metadataFilename: "small_metadata_set.tsv"
sequenceFilename: "small_sequence_set.fasta"
pangoLineageDefinitionFilename: "pango_alias.txt"
referenceGenomeFilename: "reference_genome.txt"
```

TODO ...

### Starting LAPIS

Now you can start LAPIS. You have to:
* expose port 8080 to the host: `--publish 8080:8080`
* mount the previously created database configuration into the Docker container: `--volume ~/lapisExample/config/databaseConfig.yaml:/workspace/databaseConfig.yaml`
* provide LAPIS with the SILO url: `--silo.url=http://localhost:8081`
* tell LAPIS where to find the database configuration: `lapis.databaseConfig.path=databaseConfig.yaml`

The following command put it all together:

```
docker run --detach \
  --publish 8080:8080 \
  --volume /path/to/config.yaml:/workspace/databaseConfig.yaml \
  ghcr.io/genspectrum/lapis-v2 --silo.url=http://localhost:8081 --lapis.databaseConfig.path=/workspace/databaseConfig.yaml
```

Now LAPIS should be available at http://localhost:8080.

## Using Docker Compose

TODO ...

## Further Reading

* TODO ...