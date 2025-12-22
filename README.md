# EKS-Cluster Creating

# Step - 1 
## Create Client Machine

Go to AWS 

Launch ec2 instance

connect machine

Now install 

## Install aws cli 

sudo apt update

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

apt install unzip 

unzip awscliv2.zip

sudo ./aws/install

sudo snap install aws-cli --classic

aws cli is install now install eksctl 

check version

aws cli --version

Configuration

aws configure


## Install eksctl

curl -sLO https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz

tar -xzf eksctl_Linux_amd64.tar.gz && sudo mv eksctl /usr/local/bin

eksctl version



## Install Kubectl

curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.1/2025-09-19/bin/linux/amd64/kubectl

chmod +x ./kubectl

mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH

echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc


# Now Creating Eks Cluster 

eksctl --help for help

eksctl create cluster --name k8s-cluster --region ap-south-1 --nodegroup-name my-node --node-type t2.medium --nodes 2 --managed 


# Deleting Eks Cluster 

eksctl delete cluster --name k8s-cluster --region ap-south-1
