# DVC 

## Create the DVC repo for the `minivess` dataset

Init DVC for this repo (be in the root of repo)

```commandline
dvc init
```

Add S3 remote:

```commandline
dvc remote add -d remote_storage s3://minivessdataset
```

The `data` folder needs to be inside the project for `dvc` to work (is this correct?), so copy a folder `minivess` inside the `data` and add the files to dvc repo:

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/7718aa4d-d4c4-432b-88d4-10390c0a4b7f)

```commandline
dvc add data/minivess
```

Now you don't necessarily want the data to sit inside the repo, so we can place the cache outside the repo (["shared cache"](https://realpython.com/python-data-version-control/#share-a-development-machine)) so that the `dvc` pulls the data to this (and as name implies, the cache can be now shared across various people working on the same dataset)

[![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/aa98e827-9310-4d3b-bb32-817836bf5d60)](https://realpython.com/python-data-version-control/#share-a-development-machine)

```
dvc cache dir /mnt/minivess_mlops_artifacts/data/dvc_shared_cache
```

`symlink` then the cache (should work at least on Ubuntu machines, not sure of Windows?):

```
dvc config cache.type symlink
```

Or define [an order](https://discuss.dvc.org/t/how-to-avoid-data-duplication-between-cache-and-workspace/1340/3):

```
dvc config cache.type "reflink,symlink,hardlink,copy"
```

Push these to DVC

```commandline
dvc push
```

Try deleting the local `data/minivess` and then doing:

```
dvc pull
```

You will now have the `data/minivess` in your repo but all the files are `symlinks` instead of the actual data:

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/09e07c90-6b2e-47d5-9235-44ac94bf72f3)

The actual data taking diskspace here:

![image](https://github.com/petteriTeikari/minivess_mlops/assets/1060514/7e8d4e73-59a0-4923-a263-f008c20e19bc)

### Python API for `get`

You don't necessarily want to have `bash` scripts for the download, and you could want to [get directory](https://discuss.dvc.org/t/how-to-avoid-data-duplication-between-cache-and-workspace/1340/3) with the Python API:

```
fs = DVCFileSystem(repo_dir)
dvc_dataset_location = 'data/minivess'
local_path = '...../minivess_mlops/src/../data/minivess'
fs.get(rpath=dvc_dataset_location,
       lpath=local_path,
       recursive=True)
```

Which indeed seems to download the folder, but [ignores the shared cache](https://github.com/iterative/dvc/issues/9385)? You need to [tweak the `config` input argument](https://github.com/iterative/dvc/issues/9385#issuecomment-1537271520) for `DVCFileSystem()`? 

## "Public DVC repo"

[Allow pull without AWS credentials](https://discuss.dvc.org/t/public-read-only-s3-remote/355/3)

**[AWS Setting permissions for website access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteAccessPermissionsReqd.html)**

[How to make all Objects in AWS S3 bucket public by default?](https://stackoverflow.com/questions/19176926/how-to-make-all-objects-in-aws-s3-bucket-public-by-default)

[How to efficiently use S3 remote with DVC among multiple developers with different aws configs?](https://stackoverflow.com/questions/73749934/how-to-efficiently-use-s3-remote-with-dvc-among-multiple-developers-with-differe)

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::minivessdataset/*"
            ]
        }
    ]
}
```

Add the http endpoint then as the second remote storage to your DVC config:

```
dvc remote add -d remote_readonly http://minivessdataset.s3-website.eu-north-1.amazonaws.com/
```

or you could set it as a default one for your machine using `--local` flag,
which uses `.dvc/config.local` which is `.gitignored` and will only stay on your machine.

```
dvc remote default remote_storage --local
```

## Advanced

### Continuous Integration and Deployment for Machine Learning

* DVC can manage data/models and reproducible pipelines, while [CML](https://cml.dev/) can assist with orchestration, testing and monitoring.

**Low friction:** Our sister project CML provides [lightweight machine resource orchestration](https://cml.dev/doc/self-hosted-runners) that lets you use pre-existing infrastructure. DVC and CML both provide abstraction/codification and require no external services.

### Data registry

https://dvc.org/doc/use-cases/data-registry
-> Try our [registry tutorial](https://dvc.org/doc/use-cases/data-registry/tutorial)  to learn how DVC looks and feels firsthand.

We can build a DVC project dedicated to versioning datasets (or data features, 
[ML models](https://dvc.org/doc/use-cases/model-registry), etc.). The repository contains 
the necessary metadata, as well as the entire change history. The data itself is stored in 
one or more [DVC remotes](https://dvc.org/doc/user-guide/data-management/remote-storage). 
This is what we call a **data registry** — data management middleware between ML projects and cloud storage.

### Discovering and accessing data

https://dvc.org/doc/user-guide/data-management/discovering-and-accessing-data#discovering-and-accessing-data

Assuming you've learned the basics of how to 
[track and version data](https://dvc.org/doc/start/data-management/data-versioning) with DVC, 
you might wonder: How can we access and use these artifacts outside of the DVC project? 
How do we download a model to deploy it? How to download a specific version of a model? 
How to reuse datasets across different projects?

### Python API

https://dvc.org/doc/user-guide/data-management/discovering-and-accessing-data#python-api

It's also possible to integrate your data or models directly in source code with DVC's Python API. 
This lets you access the data contents directly from within an application at runtime. For example:

```
import dvc.api

with dvc.api.open(
    'get-started/data.xml',
    repo='https://github.com/iterative/dataset-registry'
) as f:
    # f is a file-like object which can be processed normally
```

#### Example: Specify credentials for specific remote

https://dvc.org/doc/api-reference/open#example-specify-credentials-for-specific-remote

#### Example: Use different versions of data

https://dvc.org/doc/api-reference/open#example-use-different-versions-of-data

#### DVC & S3

<details>
  <summary>DVC & S3 Resources</summary>

  * [Amazon S3 and Compatible Servers](https://dvc.org/doc/user-guide/data-management/remote-storage/amazon-s3)

  * [Set up an S3 DVC Remote - Ritza Articles](https://ritza.co/articles/dvc-s3-set-up-s3-as-dvc-remote/)

</details>
