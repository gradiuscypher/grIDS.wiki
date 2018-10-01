## Introduction
These two containers will be where all of the NSM data is stored (Elasticsearch) as well as where we will be visualizing and searching our data (Kibana). These containers need to be created first, as the rest of the NSM stack will start trying to send data right away, and it's best for these containers to be there when that data is sent.

We're launching these two containers from their default images, and don't need to make any changes to them before creating them.

## Download the Elastic Docker Images
```
docker pull docker.elastic.co/elasticsearch/elasticsearch:6.4.1
docker pull docker.elastic.co/kibana/kibana:6.4.1
```

## Launch the Elasticsearch Docker Container
We'll be launching the Elasticsearch container with its default ports configured, with the hostname and container name "elastic". We're launching the container on the host network so that our Suricata container can communicate properly later in the setup. In the future, I'd like to restrict the Elastic stack to its own Docker network, but for now this is how I'm doing it. We're also mounting a Docker Volume so that the Elasticsearch data will persist through container tear downs.

```
docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" --hostname=elastic --name=elastic --network=host -t --mount source=elastic,destination=/usr/share/elasticsearch/data docker.elastic.co/elasticsearch/elasticsearch:6.4.1
```

## Launch the Kibana Docker Container
We'll be launching the Kibana container with its default ports, along with similar hostname and network configurations as the Elasticsearch container. We're also setting the `ELASTICSEARCH_URL` environment variable to `localhost:9200` so that Kibana can find our Elasticsearch container.

```
docker run -e ELASTICSEARCH_URL="http://localhost:9200" --hostname=kibana --name=kibana --network=host -p 5601:5601 -t docker.elastic.co/kibana/kibana:6.4.1
```