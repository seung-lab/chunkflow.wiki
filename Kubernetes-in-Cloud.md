# Google Cloud 
easy to use web console

# AWS
we use [kops](https://github.com/kubernetes/kops) to create clusters in AWS. It is easy to use and manage. kops is the kubectl of cluster. AWS was officially supported and it can also work with other cloud vendors. 

## Setup the key and roles
follow the setup [here](https://github.com/kubernetes/kops/blob/master/docs/aws.md).

## Create cluster

create-cluster.sh
```
#!/bin/sh


# use k8x.local in cluster name to enable gossip DNS setup
export NAME=chunkflow.k8s.local
export KOPS_STATE_STORE=s3://chunkflow-cluster-state-store

kops create cluster $NAME \
    --zones us-east-1c \
    --master-count 1 \
    --master-zones us-east-1c \
    --master-size m3.medium  \
    --master-volume-size 10 \
    --node-count 1 \
    --node-size p2.xlarge \
    --node-volume-size 20 \
    --cloud-labels "Team=MyTeam,Owner=MyName" \
    --dry-run \
    -o yaml > $NAME.yaml
```
run this script and it will generate yml file for kops

    ./create-cluster.sh 

edite the yaml file and add `maxPrice: "your_bidding_price"` under the worker section. The `maxPrice` item will make kops allocate spot instances rather than default on-demand instances. This feature was not supported in command line interface yet. That's why we need the yaml file here.

```
kops create -f chunkflow.k8s.local.yaml 
kops create secret --name chunkflow.k8s.local sshpublickey admin -i ~/.ssh/id_rsa.pub
kops update cluster chunkflow.k8s.local --yes
kubectl get nodes
```

delete cluster

    kops delete -f chunkflow.k8s.local.yaml --yes

## GPU suport
in [kops documentation](https://github.com/kubernetes/kops/tree/master/hooks/nvidia-device-plugin).

Note that the setup only support CUDA9.1 in default.

## Connect with kubectl
In default, kubectl will be set up after using kops. We'll lost the kubectl connection to AWS once we connect it to other cloud, such as Google Cloud. We can reconnect kubectl to AWS following the steps [here](https://github.com/kubernetes/kops/blob/master/docs/kubectl.md).