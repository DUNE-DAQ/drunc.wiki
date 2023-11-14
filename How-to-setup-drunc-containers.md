To use containers, you need docker. Make sure it works:

```bash
docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
70f5ac315c5a: Pull complete
Digest: sha256:4f53e2564790c8e7856ec08e384732aa38dc43c52f02952483e3f003afbf23db
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
<more useless comments from docker>
```

Then, clone `drunc` and build its image locally:
```
git clone git@github.com:DUNE-DAQ/drunc
cd drunc
docker build . -t drunc-process-manager -f Dockerfile_standalone
```

This image has the process manager in it, under the username `patreides`.

Note that the default configuration of the process manager assumes that you are running Kafka on port 30092, you need to follow [these instructions](https://github.com/DUNE-DAQ/drunc/wiki/How-to-setup-drunc-when-Kafka-is-not-provided) to have it with Pocket.

You can now execute:
```bash
docker run --rm drunc-process-manager --name drunc-pm --hostname drunc-pm
```

You now have the process manager running on port 10054.
