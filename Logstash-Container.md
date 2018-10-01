## Introduction
Our Logstash container has a bit of customization. We'll be using a small [Dockerfile](https://github.com/gradiuscypher/grIDS/blob/master/docker/logstash/Dockerfile) to create our custom image that adds our Logstash pipeline configuration to the image.

## Dockerfile Summary
The Dockerfile does two things of importance: remove the default Logstash configuration and copy our desired configuration to the image.

```
# Remove the old Logstash config
# Reference: https://www.elastic.co/guide/en/logstash/current/_configuring_logstash_for_docker.html#_custom_images
RUN rm -f /usr/share/logstash/pipeline/logstash.conf

# Copy the config to its config location
ADD beats_to_elastic.conf /usr/share/logstash/pipeline/beats_to_elastic.conf
```

## Configuration Summary
The [Logstash configuration](https://github.com/gradiuscypher/grIDS/blob/master/docker/logstash/beats_to_elastic.conf) does three things: Takes input from Filebeats on port 5044, filters for JSON input, takes the "message" field and parses it, while removing it and preventing it from being duplicated, and outputs to Elasticsearch with a dated `index` name and parsed `document_type`.

## Download the Elastic Logstash images
```
docker pull docker.elastic.co/logstash/logstash:6.4.1
```

## Build the Logstash Container
Change to the [logstash docker directory](https://github.com/gradiuscypher/grIDS/tree/master/docker/logstash) in this cloned repo on your Docker host and run the `docker build` command. This will build a new Logstash image that we'll launch in the next command.
```
docker build -t logstash .
```

## Launch the Logstash Container
This `docker run` command is very similar to previous commands run, with an environment variable to configure monitoring for Logstash.

```
docker run --hostname=logstash --name=logstash --network="host" -e "xpack.monitoring.elasticsearch.url=http://localhost:9200" -t logstash
```