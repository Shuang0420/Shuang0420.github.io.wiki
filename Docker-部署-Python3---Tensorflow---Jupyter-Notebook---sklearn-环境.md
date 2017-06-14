Tensorflow + Python3 + Jupyter Notebook + sklearn 环境部署。

[](https://hub.docker.com/r/dash00/tensorflow-python3-jupyter/)

# Download Environment
```
$ docker pull dash00/tensorflow-python3-jupyter
```

# Start Container
## Use basic container
```
$ docker run -it -p 8888:8888 dash00/tensorflow-python3-jupyter
```

## Use persistent folder
If you want to use a persistent folder for notebook, which will not be removed at the end of the container execution, run following command instead:
```
$ docker run -it -p 8888:8888 -v /$(pwd)/notebooks:/notebooks dash00/tensorflow-python3-jupyter
```

You can change /$(pwd)/notebooks by any path on the local system. If the folder does not exist, it will be created. This option maps the given local folder with the folder of the notebooks on Jupyter. This folder should contain all your notebooks indeed.


## Use Jupyter Notebook and Tensorboard in the same time
```
$ docker run  --name notebooks -d -v /$(pwd)/notebooks:/notebooks -v /$(pwd)/logs:/logs -p 8888:8888 dash00/tensorflow-python3-jupyter /run_jupyter.sh --allow-root --NotebookApp.token=''
```

```
$ docker run  --name board -d -v /$(pwd)/logs:/logs -p 6006:6006 dash00/tensorflow-python3-jupyter tensorboard --logdir /logs
```

Jupyter is available on http://<CONTAINER_IP>:8888/ and Tensorboard will be available on http://<CONTAINER_IP>:6006/


