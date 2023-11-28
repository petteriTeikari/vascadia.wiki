# BentoML Concepts

Make sure that you know the difference between Models (e.g. `bentoml models list` and Bentos (e.g. `bentoml list`)

## Models

https://docs.bentoml.org/en/latest/concepts/model.html#save-a-trained-model

## Bentos

Deployable services, containerized Bento inference
https://docs.bentoml.org/en/latest/concepts/bento.html#bentos

# Deploying to BentoML


## 1) Log a BentoML Model

Create the BentoML model. Either directly from the training pipeline or convert a MLflow model from the Model Registry to BentoML model (done atm by [`run_inference`]() -> [`import_mlflow_model_to_bentoml()`]() which outputs it to BentoML model store: `bentoml models list`)

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/5d220176-9d7f-4ea5-8d9f-70294204b861)

## 2) Containerize the model 

Create a container that you can deploy anywhere:

```
bentoml containerize minivess-segmentor:tzsezkd6t2n7qs3t --opt no-cache
```

or

```
bentoml build -f bentofile.yaml --containerize .
```

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/9af8786c-a929-4c5c-a871-989bcf86cc04)

The build is configured by the [`bentofile.yaml`]() and the actual "serving function" is in [`deployment/bentoml/service.py`]()

## 3) Push to a Image Registry

### Use Docker Hub

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/162a720c-5cc2-4c6a-a9e5-7e19329351b9)

```
docker image push --all-tags petteriteikari/minivess-segmentor
```


### Use any service (e.g. S3)

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/8eafd8c7-5fd8-427c-bfe3-b355d1f71f12)

[Import and Export Bentos](https://docs.bentoml.org/en/latest/concepts/bento.html#import-and-export-bentos) -> see [the PyFilesystem list](https://www.pyfilesystem.org/page/index-of-filesystems/)

e.g.

```
bentoml export minivess-segmentor:latest s3://minivess-bentoml-models/
```

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/c1b4f853-5a6f-4113-a731-ae5867f510c2)

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/557d2a50-0468-4821-9b16-ea46e50659d4)

or with a new name

```
bentoml export minivess-segmentor:latest s3://minivess-bentoml-models/minivess-segmentor:latest
```

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/8f72b834-fb33-4068-894d-da5c6358b438)

_and this gets overwritten, if you only want to keep one "best model" here, which you for example use for Bento Docker build_

### Bento Cloud

You need to register to [Bento Cloud](https://www.bentoml.com/cloud) which I guess is not yet open for all? https://docs.bentoml.org/en/latest/concepts/bento.html#push-and-pull-bentos

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/9214cebb-9151-4c1c-b842-cea668ddf613)

```
 * Push to BentoCloud with `bentoml push`:
    $ bentoml push minivess-segmentor:npkymud3scb4nj6o [or bentoml build --push]
```

### Possible errors

Maybe you get error saying that not all modules are found (e.g. https://github.com/bentoml/BentoML/issues/1410, and [bento_service_with_modified_sys_path.py](https://github.com/bentoml/BentoML/blob/v0.7.6/tests/bento_service_examples/bento_service_with_modified_sys_path.py)):

```
ModuleNotFoundError: No module named 'src.inference'
```

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/7a0f35f8-7ab4-484f-a326-28989e44ef0b)

See [Custom build context](https://docs.bentoml.org/en/latest/concepts/bento.html#custom-build-context)

## BentoML with Github Actions

* [BentoML GitHub Actions](https://docs.bentoml.org/en/latest/guides/github-actions.html)

* [Workflow runs · bentoml/BentoML](https://github.com/bentoml/BentoML/actions)

* [bentoml/deploy-bento-action](https://github.com/bentoml/deploy-bento-action)

* [Actions · bentoml/gallery](https://github.com/bentoml/gallery/actions)

## Extra Resources

* [Deploy a Transformer model with BentoML](https://docs.bentoml.org/en/latest/quickstarts/deploy-a-transformer-model-with-bentoml.html?_gl=1*8rihoa*_gcl_au*MTYwOTcyMzI2My4xNjk4OTQxMDg1)

* [MLflow - BentoML](https://docs.bentoml.org/en/latest/integrations/mlflow.html#import-an-mlflow-model)

* [Deploying the best model in a few minutes with BentoML and MLFlow](https://medium.com/codex/deploying-the-best-model-in-a-few-minutes-with-bentoml-and-mlflow-dd28befd5caa): Simplifying your MLOps stack with MLFlow and BentoML

* [MLOps With BentoML](https://bentoml.com/blog/mlops-with-bentoml)

* [MathiasGruber/download_mlflow_model.py : Downloading mlflow model and packing into BentoML](https://gist.github.com/MathiasGruber/3b0fac40ddfb28cdbb5892cef62c108a)

* [Model Serving With BentoML And Continuous Retraining](https://bentoml.com/blog/model-serving-with-bentoml-and-continuous-retraining)

* [BentoML: Create An ML Powered Prediction Service In Minutes](https://bentoml.com/blog/bentoml-create-an-ml-powered-prediction-service-in-minutes)

* [Streamline Production ML With BentoML And Kubeflow](https://bentoml.com/blog/streamline-production-ml-with-bentoml-and-kubeflow)

* [Deploying Hugging Face Models with BentoML](https://huggingface.co/blog/deploy-deepfloydif-using-bentoml)

* [BentoML Tracing](https://docs.bentoml.org/en/latest/guides/tracing.html): _BentoML comes with built-in tracing support, with [OpenTelemetry](https://docs.bentoml.org/en/latest/guides/logging.html#opentelemetry-compatible). This means users can then use any of the OpenTelemetry compatible tracing tools to visualize and analyze the traces._

* [Via bentoml.Server API](https://docs.bentoml.org/en/latest/concepts/bento.html#via-bentoml-server-api): _For those working within scripting environments or running Python-based tests where using the CLI might be difficult, the bentoml.Server API offers a more programmatic way to serve and interact with your Bento. It gives you detailed control over the server lifecycle_