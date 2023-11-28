# Dockerize `minivess_mlops`

## Prerequisites

* Install [Docker](https://docs.docker.com/engine/install/ubuntu/) ("Install using the Apt repository"), and do [post-installation stuff](https://docs.docker.com/engine/install/linux-postinstall/) (Manage Docker as a non-root user)
* Install Docker Compose
* Install [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker)

<details>
  <summary>Possible troubleshooting</summary>

  * If you got your `hello-world` first working with the group adds, and it stops from working, it might be fixed by `sudo chmod   666 /var/run/docker.sock` (see ["How to fix docker: Got permission denied while trying to connect to the Docker daemon socket"](https://www.digitalocean.com/community/questions/how-to-fix-docker-got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket))

</details>

## To create (Docker Compose)

We use a [`docker-compose.yml`]() approach inspired by the [Docker(volumes) with DVC for Versioning data and Models for ML projects
](https://medium.com/analytics-vidhya/docker-volumes-with-dvc-for-versioning-data-and-models-for-ml-projects-4885935db3ec) (see also ["Develop like a Pro with NVIDIA + Docker + VS Code + PyTorch
"](https://blog.roboflow.com/nvidia-docker-vscode-pytorch/) and [tae-jun](https://gist.github.com/tae-jun)/[Dockerfile](https://gist.github.com/tae-jun/871e62542670c6fdd48a7f098dbbb80c) for some more examples of the file definition)

To build the image (look how much cleaner the call as the input arguments are defined inside the `.yml`):

```
docker compose -f deployment/docker-compose.yml build
```

<details>
  <summary>Screenshot</summary>

  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/919beae1-fed5-4fe1-823f-6bda9f0363e9)
  `naming to docker.io/petteriteikari/minivess-mlops-train:latest`
</details>

### Docker structure

There are now 2 Docker images:

1. `minivess-mlops-env` (build with `Dockerfile_env`) "intermediate" Docker image with all the libraries installed but no code (`git clone`) nor any data (`dvc pull`), and no secret stuff so this could be public easily. Github Actions `env_docker-image.yml` builds this Docker that gets used then for images below without having to rebuild this.

<details>
  <summary>Building just the `env`</summary>

  ```
  docker build --file Dockerfile_env --tag petteriteikari/minivess-mlops-env:latest --no-cache .
  ```

  ```
  docker run -it petteriteikari/minivess-mlops-env /bin/bash
  ```


</details>


2. `minivess-mlops-train` that is based on the previous image, and contains all the code and the data (see `Dockerfile`) 

<details>
  <summary>Building just the `train`</summary>

  ```
  docker build -f deployment/Dockerfile -t petteriteikari/minivess-mlops-train:latest .
  ```
  
  Quick'n'dirty run (you need to uncomment the `ENTRYPOINT [ "entrypoint.sh"]` in order top run the `bash`, and re-build the image) for insides:

  ```
  docker run -it -v ${HOME}/.aws:/home/minivessuser/.aws:ro petteriteikari/minivess-mlops-train /bin/bash
  ```

  The insides should look like this with the copied/pulled repo in `app`:

  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/4f850d85-9093-4f68-ab1d-c971fd4a8193)

  Simple run without any S3 buckets mounted:
  ```
  docker run -it -v ${HOME}/.aws:/home/minivessuser/.aws:ro petteriteikari/minivess-mlops-train -c task_config.yaml -run test_dataload
  ```

  If you have S3 mounting on your `entrypoint.sh`:

  ```
  docker run -it --rm \
    -v ${HOME}/.aws:/home/minivessuser/.aws:ro \
    -e S3_ARTIFACTS=minivess-artifacts \
    -e DOCKER_ARTIFACTS=/mnt/minivess-artifacts \
    -e S3_CACHE=minivess-dvc-cache \
    -e DOCKER_CACHE=/mnt/minivess-dvc-cache \
    --privileged --cap-add SYS_ADMIN \
    --device /dev/fuse \
    petteriteikari/minivess-mlops-train
  ```

  And if you run this as Github Action, you would like to drop the `it` flag (_The -t (or --tty) flag tells Docker to allocate a virtual terminal session within the container. This is commonly used with the -i (or --interactive) option, which keeps STDIN open even if running in detached mode (more about that later)_):

  ```

  ``` 

  Or debug the S3 mounting locally, the basic command:
  ```  
  mkdir $HOME/mount_test_artifacts && mount-s3 --region eu-north-1 minivess-artifacts $HOME/mount_test_artifacts
  ```

  Uncomment first the `user_allow_other`, or `echo "user_allow_other" >> /etc/fuse.conf` for the advanced command in use (see `mount-s3 --help`):
  ```
  mkdir $HOME/mount_test_artifacts && mount-s3 -f  --allow-delete --allow-other --region eu-north-1 minivess-artifacts $HOME/mount_test_artifacts
  ```
  
  The foreground `-f` flag off-the-box can give this error ([AWS Common Runtime (CRT)](https://docs.aws.amazon.com/sdkref/latest/guide/common-runtime.html)):
  ```
  WARN mountpoint_s3::instance: EC2 instance info not retrieved: IMDS query failed

  Caused by:
      0: Unknown CRT error
      1: CRT error 1049: aws-c-io: AWS_IO_SOCKET_NO_ROUTE_TO_HOST, socket connect failure, no route to host.
  WARN mount_s3: failed to detect network throughput: failed to retrieve instance type
  ```  


</details>

You could have a 3rd image when you start serving the model which could be named liked `minivess-mlops-inference`


### Manual push to Docker Hub

```
docker login
docker push petteriteikari/minivess-mlops-train:latest
```

### Extra flags?


When using to run code, you might want to add the following arguments (_explore_):

```
-u minivessuser -p 8080:8080 --runtime=nvidia --gpus all
```

## S3 volume mounted to Docker as a volume

Using the newish [mountpoint-s3](https://github.com/awslabs/mountpoint-s3) ([The inside story on Mountpoint for Amazon S3, a high-performance open source file client](https://aws.amazon.com/blogs/storage/the-inside-story-on-mountpoint-for-amazon-s3-a-high-performance-open-source-file-client/)), we can mount S3 volumes (see e.g. [Configuring Mountpoint for Amazon S3](https://github.com/awslabs/mountpoint-s3/blob/main/doc/CONFIGURATION.md#configuring-mountpoint-for-amazon-s3))

After installing either locally or to your desired Docker image, the mount command is rather simple:

```
mount-s3 --region eu-north-1 --allow-delete --allow-other minivess-dvc-cache minivess-dvc-cache
```

And when you have this line for example in the `entrypoint.sh` of your Docker image, you can run the container with:

```
docker run -it -v ${HOME}/.aws:/home/minivessuser/.aws:ro -e S3_ARTIFACTS=minivess-artifacts -e DOCKER_ARTIFACTS=/mnt/minivess-artifacts --privileged --cap-add SYS_ADMIN --device /dev/fuse petteriteikari/minivess-mlops-train -c task_config.yaml -run test_dataload -s3
```

<details>
  <summary>`mountpoint-s3` resources</summary>

  * [ktruckenmiller/aws-mountpoint-s3: A docker example for using s3 mountpoint](https://github.com/ktruckenmiller/aws-mountpoint-s3) 
  * [A comparative analysis of Mountpoint for S3, S3FS and Goofys](https://medium.com/@maksym.lutskyi/a-comparative-analysis-of-mountpoint-for-s3-s3fs-and-goofys-9a097a25)

  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/3b5e9c10-1824-4117-b660-e410be0e2cfd)

  _Goofys would seem to allow [the highest throughput](https://medium.com/@maksym.lutskyi/a-comparative-analysis-of-mountpoint-for-s3-s3fs-and-goofys-9a097a25)_

</details>


<details>
  <summary>Alternative 1: S3FS</summary>

  We are going to install `s3fs-fuse` (`sudo apt install s3fs`) which allows mounting of S3 buckets "as folders" (see e.g. 
  Load data directly from S3 buckets using s3fs-fuse[](https://docs.lightly.ai/self-supervised- 
  learning/docker_archive/integration/s3fs-fuse.html#load-data-directly-from-s3-buckets-using-s3fs-fuse))

  Assuming that you already have AWS credentials in `.aws/credentials` and has the name = `default`

  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/cb510974-b13e-45fa-830f-2dfab4f93675)

  ```
  sudo apt install s3fs
  mkdir ${HOME}/s3_mount_test
  s3fs minivessdataset ${HOME}/s3_mount_test -o profile=default
  ```

  You should see then the files on your local disk:

  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/23c6bac6-182f-4a5e-8d65-a9d939a9200e)

  If you don't have, and have the AWS Secrets coming from Github secrets, the same can be achieved via `.passwd-s3fs`:

  ```
  echo ACCESS_KEY_ID:SECRET_ACCESS_KEY > ${HOME}/.passwd-s3fs
  chmod 600 ${HOME}/.passwd-s3fs
  s3fs mybucket /path/to/mountpoint -o passwd_file=${HOME}/.passwd-s3fs
  ```

  If you want some `debug` output:

  ```
  s3fs minivessdataset ${HOME}/s3_mount_test -o profile=default -o dbglevel=info -f -o curldbg
  ```
 
  Problem example when you already had mounted the volume (`nonmount`):
 
  ![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/6677776b-3482-4367-a009-059784cd7bee)

  See some more advanced examples for in https://github.com/s3fs-fuse/s3fs-fuse#examples

</details>

<details>
  <summary>Alternative 2: S3FS + rexray/rexray</summary>

  See [Sourav Chatterjee: "AWS S3 as Docker volumes"](https://dev.to/chattes/s3-as-docker-volumes-3bkd) on how to use [rexray/rexray](https://github.com/rexray/rexray)

  ```
  docker plugin install rexray/s3fs:latest S3FS_REGION=eu-north-1 S3FS_OPTIONS="allow_other,iam_role=auto,umask=000" --grant-all-permissions
  ```

  Check that it got installed:

  ```
  docker plugin ls
  ```

  You might hit the `rexray.sock: connect: no such file or directory` error and work from debugging that. If you installed already and have the plugin disabled, you can try to enable it for [some error messages](https://github.com/rexray/rexray/issues/1255):

  ```
  docker plugin enable rexray/s3fs
  ```

  with the error:

  ```
  Error response from daemon: dial unix /run/docker/plugins/a454389439773be4203f4f2f87477adc07b1fcc5bdf1f162ed1f082292423f04/rexray.sock: connect: no such file or directory
  ```

</details>


<details>
  <summary>S3 Mount resources:</summary>

  * [Mounting S3 bucket in docker containers on kubernetes](https://blog.meain.io/2020/mounting-s3-bucket-kube/)

  * [Is it possible to mount an S3 bucket in a Docker container?](https://www.quora.com/Is-it-possible-to-mount-an-S3-bucket-in-a-Docker-container)
</details>


### Handling secrets with Docker

Recommeded method seems to be to use `` with `docker build`

So that your Dockerfile gets a line like this (remove the `cat ` when you are actually pushing this somewhere, and use `root` instead of $HOME if you have not created a "Docker user". You could also want to [pass the `config`](https://stackoverflow.com/a/73285271)):

```
RUN --mount=type=secret,id=aws_credentials,target=$HOME/.aws/credentials cat $HOME/.aws/credentials
```

And add these `build` arguments so that your local AWS credentials are copied inside the Docker with leaving a trace:

```
DOCKER_BUILDKIT=1 docker build -t petteriteikari/minivess-mlops-train:latest --progress=plain --secret id=aws_credentials,src=$HOME/.aws/credentials .
```

<details>
  <summary>Docker secret handling references:</summary>

  * [Don't leak your Docker image's build secrets - Python⇒Speed](https://pythonspeed.com/articles/docker-build-secrets/)

  * [How to use Docker Build Args and Environment Variables](https://refine.dev/blog/docker-build-args-and-env-vars/#conclusion)

  * [how do you manage secret values with docker-compose v3.1?](https://stackoverflow.com/a/42151570)

  * [How do you specify AWS credentials when running AWS CLI from a Dockerfile in an AWS SAM pipeline?](https://stackoverflow.com/a/70310847)

  * [What is the best way to pass AWS credentials to a Docker container?](https://stackoverflow.com/a/56077990)

  * [Secret files not mounted in /run/secrets](https://github.com/docker/compose/issues/9822)

  * [BentoML: Access AWS credentials during image build](https://docs.bentoml.org/en/latest/guides/containerization.html#mount-credentials-from-host)

  Docker security in general:

  * [How Secrets Leak out of Docker Images](https://trufflesecurity.com/blog/how-secrets-leak-out-of-docker-images/)

  * [Finding leaked secrets in your Docker image with a scanner](https://pythonspeed.com/articles/docker-secret-scanner/)

  * [Manage sensitive data with Docker secrets](https://docs.docker.com/engine/swarm/secrets/)

</details>

# Docker resources

<details>
  <summary>Appendix: Docker use refresher</summary>
  

  If you want to run single commands _outside_ of the Docker

  ```
  docker run --rm petteriteikari/minivess-mlops-train:latest which python3
    /usr/bin/python3
  docker run --rm petteriteikari/minivess-mlops-train:latest python3 --version
    Python 3.8.18
  ```
</details>

## Optimize Docker image size

See "Zhang, Huaifeng, Fahmi Abdulqadir Ahmed, Dyako Fatih, Akayou Kitessa, Mohannad Alhanahnah, Philipp Leitner, and Ahmed Ali-Eldin. “Machine Learning Systems Are Bloated and Vulnerable.” arXiv, May 8, 2023. https://doi.org/10.48550/arXiv.2212.09437."

* [How To Reduce Docker Image Size: 5 Optimization Methods](https://devopscube.com/reduce-docker-image-size/)

* [8 tricks to optimize your Docker image size](https://www.augmentedmind.de/2022/02/06/optimize-docker-image-size/)

* [Optimize your Image Size](https://www.stereolabs.com/docs/docker/creating-your-image/#optimize-your-image-size)

* [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

## Docker security

* [the 12 best tips to optimize Docker image security](https://www.augmentedmind.de/2022/02/20/optimize-docker-image-security/)

* [Docker non-root User Best Practices for Python Images?](https://stackoverflow.com/questions/70520205/docker-non-root-user-best-practices-for-python-images)

## Create Docker APIs

* [How to Dockerize Python FastAPI Application](https://tecadmin.net/how-to-dockerize-python-fastapi-application/)

## Using NVIDIA GPUs to run scripts in Docker

[nvidia/cuda - Docker Image](https://hub.docker.com/r/nvidia/cuda):

Overview of Images
Three flavors of images are provided:

`base`: Includes the CUDA runtime (cudart)
`runtime`: Builds on the base and includes the [CUDA math libraries](https://developer.nvidia.com/gpu-accelerated-libraries), and [NCCL](https://developer.nvidia.com/nccl). A `runtime` image that also includes [cuDNN](https://developer.nvidia.com/cudnn) is available.
`devel`: Builds on the runtime and includes headers, development tools for building CUDA images. These images are particularly useful for multi-stage builds.
The Dockerfiles for the images are open-source and licensed under 3-clause BSD. For more information see the Supported Tags section below.

### Resources

* [Installing the NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

* [Create Dockerfile with CUDA. 1. Overview](https://medium.com/@wandrys.sousa/create-dockerfile-with-cuda-b01873006a14)

* [Containers For Deep Learning Frameworks User Guide](https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html)